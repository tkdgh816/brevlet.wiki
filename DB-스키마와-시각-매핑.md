## 목표

이 문서는 JPA 전환 전 Spring JDBC 구현을 기준으로 작성했습니다. MySQL 스키마와 UTC 변환 규칙은 전환 후에도 유지합니다. 아래의 JDBC 코드, 프로필, 검증 범위는 당시 기록이며, 현재 엔티티 매핑과 H2·MySQL 설정은 [JPA 전환 기록](JPA-전환-기록)에서 확인할 수 있습니다.

## 1. 현재 스키마

프로젝트의 `src/main/resources/schema.sql` 기준입니다.

```sql
CREATE TABLE shorten_urls (
    shorten_url_key CHAR(8)
        CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    original_url VARCHAR(2048) NOT NULL,
    redirect_count BIGINT NOT NULL,
    expires_at DATETIME(6) NULL,
    PRIMARY KEY (shorten_url_key),
    INDEX idx_shorten_url_expires_at (expires_at)
);
```

| 컬럼 | 현재 규칙 |
|---|---|
| `shorten_url_key` | 8자리 기본 키이며 대소문자를 구분합니다. |
| `original_url` | 최대 2,048자이며 DTO에도 같은 길이 제한을 둡니다. |
| `redirect_count` | 부호 있는 `BIGINT`입니다. DB 기본값은 없고 객체 생성 시 0으로 설정해 저장합니다. |
| `expires_at` | `NULL`이면 만료 없음입니다. 값이 있으면 UTC 기준 시각으로 해석합니다. |

`deleted_at` 컬럼과 소프트 삭제는 없습니다. 만료된 행은 그대로 유지합니다. `expires_at` 인덱스는 존재하지만 현재 저장소에는 만료 목록 조회나 정리 쿼리가 없습니다.

### 키 컬럼의 문자셋과 콜레이션

키는 대문자와 소문자를 모두 사용하므로 `ascii_bin`으로 구분합니다. 이 컬럼에 대소문자를 구분하지 않는 콜레이션을 쓰면 애플리케이션의 키 규칙과 DB 비교 규칙이 달라질 수 있습니다.

`COLLATION 'ascii_bin' is not valid for CHARACTER SET 'latin1'` 오류는 문자셋과 콜레이션이 맞지 않을 때 발생합니다. 현재 스키마처럼 `CHARACTER SET ascii COLLATE ascii_bin`을 함께 지정합니다. 오류만으로 MySQL 버전을 판단하지 않고 실제 DB·테이블·컬럼 설정을 확인해야 합니다.

## 2. `Instant`와 `DATETIME(6)` 변환

`Instant`는 하나의 시점이고, `DATETIME`은 시간대 정보 없이 날짜와 시각만 저장합니다. 따라서 DB에 저장한 숫자를 어느 시간대 기준으로 읽을지 약속해야 합니다. 프로젝트에서는 UTC를 사용합니다.

```java
private static LocalDateTime toLocalDateTime(Instant instant) {
    return instant == null
            ? null
            : LocalDateTime.ofInstant(instant, ZoneOffset.UTC);
}

private static Instant toInstant(LocalDateTime time) {
    return time == null
            ? null
            : time.toInstant(ZoneOffset.UTC);
}
```

```text
저장: 2026-11-16T12:00:00Z → 2026-11-16T12:00:00 → DB
조회: DB의 2026-11-16 12:00:00 → UTC로 해석 → 2026-11-16T12:00:00Z
```

`LocalDateTime` 자체가 UTC를 뜻하지는 않습니다. 위 코드가 `ZoneOffset.UTC`를 명시했기 때문에 UTC 기준 숫자로 변환합니다. DB에는 시간대가 남지 않으므로 읽을 때도 같은 기준을 적용해야 합니다.

### 저장 파라미터 변환

`BeanPropertySqlParameterSource`로 getter 값을 읽되, `Instant`이면 UTC `LocalDateTime`으로 변환합니다.

```java
return new BeanPropertySqlParameterSource(shortenUrl) {
    @Override
    public @Nullable Object getValue(String paramName) {
        Object value = super.getValue(paramName);
        return value instanceof Instant instant ? toLocalDateTime(instant) : value;
    }
};
```

`expiresAt`이 `null`이면 그대로 전달됩니다. 이 변환은 해당 파라미터 소스에만 적용되므로, 향후 다른 방식으로 시각 파라미터를 추가한다면 같은 UTC 규칙을 적용해야 합니다.

### 조회와 객체 복원

```java
Instant expiresAt = toInstant(rs.getObject("expires_at", LocalDateTime.class));
return ShortenUrl.restore(originalUrl, shortenUrlKey, redirectCount, expiresAt);
```

`restore`는 저장된 횟수까지 복원합니다. 새 객체용 생성자는 횟수를 0으로 초기화하므로 조회 시에는 복원용 팩토리를 사용합니다.

### 정밀도

`DATETIME(6)`의 6은 시간대가 아니라 소수점 이하 초의 자릿수입니다. `Instant`는 나노초까지, DB 컬럼은 마이크로초까지 표현합니다.

현재는 저장 전에 `truncatedTo(ChronoUnit.MICROS)`를 호출하지 않습니다. 저장 후 값의 정밀도가 달라질 수 있으며, 실제 반올림·절단 동작과 만료 경계에 미치는 영향은 사용하는 MySQL 환경에서 검증해야 합니다.

## 3. JDBC 저장과 조회

### 저장과 키 충돌

`save`는 `INSERT`만 수행합니다. `DuplicateKeyException`을 도메인의 `ShortenUrlKeyConflictException`으로 바꾸고, 서비스가 최대 5번 키 생성·저장을 시도합니다. 저장 전에 중복 조회를 하는 방식은 현재 사용하지 않습니다.

### 결과가 없을 때

`queryForObject`는 결과가 없으면 `EmptyResultDataAccessException`을 던집니다. 저장소는 이를 `Optional.empty()`로 바꿉니다. 키는 기본 키이므로 조회 결과는 최대 한 건입니다.

### 리다이렉트 횟수 갱신

```sql
UPDATE shorten_urls
SET redirect_count = redirect_count + 1
WHERE shorten_url_key = :shortenUrlKey;
```

DB가 현재 값에서 증가시키므로, 애플리케이션이 읽은 과거 값을 다시 저장하며 증가분을 덮어쓰는 문제를 피합니다. 다만 조회·만료 판단·횟수 증가 전체가 하나의 원자적 작업인 것은 아닙니다.

`test` 프로필의 메모리 구현은 객체의 `redirectCount++`를 호출합니다. `ConcurrentHashMap`을 사용한다고 객체 내부의 증가까지 원자적이 되는 것은 아니므로 DB 구현과 같은 동시성 보장을 주장하지 않습니다.

## 4. 프로필과 초기화

| 프로필 | 저장소 | 설정 |
|---|---|---|
| `prod` (기본) | `DatabaseShortenUrlRepository` | MySQL 사용 |
| `test` | `InMemoryShortenUrlRepository` | DataSource 자동 설정 제외 |

MySQL 기본 주소는 `localhost:3308/shorten_url_management`이며 `DB_USERNAME`, `DB_PASSWORD`로 계정을 설정합니다. 스키마는 초기 DB에 수동 적용합니다. 현재 Flyway 같은 마이그레이션 도구는 없습니다.

## 5. 검증 범위와 후속 검토

- 현재 서비스 테스트는 인메모리 저장소를 사용하고 컨트롤러 테스트는 서비스를 모킹합니다. 실제 MySQL 저장·조회 검증으로 볼 수 없습니다.
- UTC 변환의 DB 왕복, `NULL`, 대소문자 키 구분, 시각 정밀도를 통합 테스트로 확인할 필요가 있습니다.
- 저장 전 마이크로초 절단과 동시 접속 횟수 검증을 검토합니다.
- 정리 쿼리와 소프트 삭제는 [스케줄러 설계안](스케줄러-사용-및-구성-방식)의 미구현 항목입니다.
