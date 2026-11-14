## 목표

`ShortenUrl`을 MySQL에 저장하고 읽을 때, 도메인의 `Instant`(UTC)와 DB의 `DATETIME`을 어긋남 없이 매핑한다. Spring JDBC(`NamedParameterJdbcTemplate`)를 사용하며, 인메모리 구현과 같은 `ShortenUrlRepository` 인터페이스를 따른다.

## 1. 스키마

> 아래 DDL은 설계 예시다. 실제 사용한 DDL로 교체할 것.

```sql
CREATE TABLE shorten_urls (
    shorten_url_key CHAR(8)
        CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    original_url    VARCHAR(2048) NOT NULL,
    redirect_count  BIGINT UNSIGNED NOT NULL DEFAULT 0,
    expires_at      DATETIME(6) NOT NULL,
    deleted_at      DATETIME(6) NULL,
    PRIMARY KEY (shorten_url_key),
    INDEX idx_shorten_urls_expires_at (expires_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 컬럼 설계
| 컬럼 | 결정 | 이유 |
|---|---|---|
| `shorten_url_key` | `CHAR(8)`, 기본 키 | 도메인에 별도 `id`가 없고 키가 이미 유일하다. 기본 키라서 유니크 제약이 자동으로 걸리고, 행을 지우지 않으므로 키 재사용이 막힌다. 길이는 `KEY_LENGTH = 8`과 맞춘다. |
| `original_url` | `VARCHAR(2048)` | 브라우저가 실질적으로 다루는 길이다. DTO에도 같은 길이 제한을 두면 DB 오류 대신 400으로 막을 수 있다. |
| `redirect_count` | `BIGINT UNSIGNED`, 기본값 0 | 음수가 될 수 없는 카운터다. |
| `expires_at` | `DATETIME(6)`, NOT NULL | 기본값이 항상 적용되므로 필수다. |
| `deleted_at` | `DATETIME(6)`, NULL 허용 | `NULL`이 "삭제되지 않음"이라 도메인의 `deletedAt == null`과 그대로 대응된다. |

### 키 컬럼의 콜레이션
키는 대문자와 소문자를 모두 쓰는 Base56(`23456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnpqrstuvwxyz`)이라 **대소문자를 구분**해야 한다. MySQL의 기본 콜레이션은 대소문자를 구분하지 않아서 `Ab2...`와 `ab2...`를 같은 키로 보고, 중복 오류가 나거나 엉뚱한 행이 조회될 수 있다. 그래서 `ascii_bin`(바이트 비교)을 쓴다. `ascii`는 한 글자가 1바이트라 인덱스도 작다.

> 헷갈리기 쉬운 문자(`0`, `O`, `1`, `l`, `I`)를 뺀 Base56 문자셋이라, 사람이 읽거나 옮겨 적을 때 실수가 줄어든다.

### 문자셋 오류를 만났을 때
`COLLATION 'ascii_bin' is not valid for CHARACTER SET 'latin1'`

- 원인: `COLLATE ascii_bin`만 쓰고 `CHARACTER SET ascii`를 빼먹으면, 컬럼 문자셋이 DB·테이블 기본값으로 잡힌다. 그 기본값이 `latin1`이면 `ascii_bin`이 그 문자셋의 콜레이션이 아니라고 거부한다.
- 해결: 컬럼에 `CHARACTER SET ascii COLLATE ascii_bin`을 **둘 다** 적는다.
- 참고: MySQL 8.0부터 기본 문자셋은 `utf8mb4`다. 그런데 `latin1`이 나왔다면 5.7 이하이거나, 설정 파일 또는 DB 생성 시 문자셋이 지정된 경우다. 확인은 `SHOW VARIABLES LIKE 'character_set_server'`와 `information_schema.schemata`로 한다.
- 대안: `COLLATE utf8mb4_bin`만 써도 문자셋이 자동으로 정해진다.

### 소프트 삭제와 인덱스
- 정리 작업은 행을 지우지 않고 `deleted_at`만 기록한다. 그래서 행이 남고, 기본 키(유니크)가 그 키를 계속 점유해 재사용이 막힌다.
- 스케줄러가 `expires_at`으로 만료된 행을 찾으므로 `expires_at`에 인덱스를 둔다. 정리 대상이 `deleted_at IS NULL AND expires_at <= ?`이므로 `(deleted_at, expires_at)` 복합 인덱스가 더 알맞을 수 있다. (확인 필요)

## 2. 시각 매핑: `Instant` ↔ `DATETIME`

### 문제
`DATETIME`에는 타임존 정보가 없다. `Instant`를 JDBC 드라이버에 그대로 맡기면 변환 방식이 드라이버 버전과 연결 타임존 설정에 좌우된다.

### 해결: 코드에서 UTC `LocalDateTime`으로 직접 변환
```java
private static LocalDateTime toLocalDateTime(Instant instant) {
    return instant == null ? null : LocalDateTime.ofInstant(instant, ZoneOffset.UTC);
}

private static Instant toInstant(LocalDateTime time) {
    return time == null ? null : time.toInstant(ZoneOffset.UTC);
}
```

- 저장 시 `Instant` → UTC `LocalDateTime`, 조회 시 `LocalDateTime` → `Instant`.
- `LocalDateTime`은 드라이버가 값을 그대로 전달하므로, "UTC로 저장한다"가 코드에 명시되고 서버·연결 타임존 설정과 무관하게 같은 값이 들어간다.
- 변환 메서드를 레포지토리 안 한 곳에 모아 두었다.

### 저장: `SqlParameterSource`
`BeanPropertySqlParameterSource`는 객체의 getter를 그대로 파라미터로 쓰는데, `Instant` 필드는 그대로 넘어간다. 이를 `getValue`를 재정의해서 `Instant`일 때만 변환하는 방식으로 풀었다.

```java
return new BeanPropertySqlParameterSource(shortenUrl) {
    @Override
    public Object getValue(String paramName) {
        Object value = super.getValue(paramName);
        return value instanceof Instant instant ? toLocalDateTime(instant) : value;
    }
};
```

- 장점: 파라미터 이름이 도메인 getter 이름과 같고, 필드를 일일이 `addValue`하지 않아도 된다.
- 한계: 새 시각 필드가 생겨도 자동으로 변환되는 대신, 직접 `MapSqlParameterSource`를 만드는 곳(`deleteExpired` 등)에서는 변환을 잊기 쉽다.

### 조회: `RowMapper`
```java
Instant expiresAt = toInstant(rs.getObject("expires_at", LocalDateTime.class));
Instant deletedAt = toInstant(rs.getObject("deleted_at", LocalDateTime.class));
return ShortenUrl.restore(originalUrl, shortenUrlKey, redirectCount, expiresAt, deletedAt);
```

- `restore(...)`는 DB 값으로 객체를 복원하는 정적 팩토리다. 기존 생성자는 `redirectCount`를 0으로, `deletedAt`을 `null`로 고정하기 때문에 별도로 만들었다.
- `NULL` 가능한 컬럼은 `getObject(..., LocalDateTime.class)`로 읽어야 `NULL`이 `null`로 온다.

### 정밀도
- 컬럼은 마이크로초(`DATETIME(6)`)까지 저장한다. `Instant.now()`는 나노초를 가질 수 있어, 저장 후 읽은 값이 달라질 수 있다.
- MySQL은 초과 자릿수를 버리지 않고 반올림할 수도 있어서, 저장 전에 `truncatedTo(ChronoUnit.MICROS)`로 직접 자르는 것이 예측 가능하다. (현재 코드는 자르지 않음, 적용 여부 확인 필요)
- 비교 테스트에서는 저장/조회 후 값을 마이크로초로 맞춰서 비교한다.

## 3. Spring JDBC 사용 방식

### `queryForObject`와 `Optional`
`queryForObject`는 결과가 정확히 한 건이라고 가정한다. 0건이면 `EmptyResultDataAccessException`이 나서, 잡아서 `Optional.empty()`로 바꾼다.

```java
try {
    return Optional.of(jdbcTemplate.queryForObject(sql, params, ROW_MAPPER));
} catch (EmptyResultDataAccessException e) {
    return Optional.empty();
}
```

대안으로 `query(...).stream().findFirst()`나 `JdbcClient`의 `.optional()`이 있다. 키가 기본 키라 결과는 최대 한 건이다.

### 리다이렉트 수는 원자적 갱신
처음에는 "조회 → 증가 → 전체 저장" 방식이었는데, 동시에 두 요청이 오면 한쪽 증가가 사라지고(lost update), 정리 작업이 찍은 `deleted_at`을 되돌릴 수도 있다. 그래서 컬럼 하나만 한 문장으로 갱신한다.

```sql
UPDATE shorten_urls SET redirect_count = redirect_count + 1 WHERE shorten_url_key = :shortenUrlKey
```

`save`는 `INSERT`만 하고, 이후 변경은 필요한 컬럼만 갱신하는 메서드(`increaseRedirectCount`, `delete`, `deleteExpired`)로 나눈 구조다.

### 정리 쿼리의 조건과 도메인 규칙
```sql
UPDATE shorten_urls SET deleted_at = :now
WHERE deleted_at IS NULL AND expires_at <= :now
```

- 도메인은 `deletedAt == null && expiresAt.isAfter(now)`일 때 사용 가능이라고 본다. 정리 조건은 그 반대(사용 불가이면서 아직 삭제 표시가 없는 행)다.
- `expires_at < :now`가 아니라 `<=`여야 `now == expiresAt`인 경계에서 도메인과 어긋나지 않는다.
- 같은 규칙이 도메인과 SQL 두 곳에 있다. SQL은 성능을 위한 복사본이고, 정본은 도메인이다. 조회 시 판단(도메인)이 막아 주니 정리가 늦어도 안전하다. 둘이 같은 결과를 내는지는 경계 시각 테스트로 고정한다.

## 4. 프로필 구성

- `@Profile("prod")`가 붙은 `DatabaseShortenUrlRepository`와 인메모리 구현이 같은 인터페이스를 구현한다.
- 의존성은 `spring-boot-starter-jdbc`와 `mysql-connector-j`다.
- 스키마 변경 이력을 SQL 파일로 관리하려면 Flyway 같은 마이그레이션 도구를 도입한다. 아직은 스키마를 수동으로 만든다. (계획)

## 5. 남은 고민 / 확인 필요

- `delete`는 `Instant`를 `LocalDateTime`으로 변환하지 않고 그대로 파라미터로 넘기고 있다. 드라이버가 `Instant`를 어떻게 처리하는지에 따라 값이 어긋날 수 있어서 `toLocalDateTime`을 거치도록 통일할지 확인
- 저장 전 `MICROS` 절단 적용 여부와 정밀도 테스트
- `(deleted_at, expires_at)` 복합 인덱스 필요 여부
- Flyway 도입 시점
- 서버 타임존이 UTC가 아닌 환경(예: 한국 시간대)에서 저장·조회가 같은 값인지 검증
- 정리 쿼리의 건수 제한 (현재는 한 번에 전부 처리)