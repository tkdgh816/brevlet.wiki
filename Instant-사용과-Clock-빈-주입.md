## 목표

만료 시각은 `Instant`로 표현하고, 현재 시각은 주입한 `Clock`에서 구합니다. 시간에 의존하는 기능을 실제로 기다리지 않고 테스트할 수 있도록 구성합니다.

## 1. 만료 시각은 `Instant`

| 타입 | 표현하는 것 | 프로젝트에서의 역할 |
|---|---|---|
| `Instant` | 전 세계에서 하나로 정해지는 시점 | 도메인의 만료 시각과 현재 시각 비교 |
| `LocalDateTime` | 시간대 정보가 없는 날짜와 시각 | DB 저장·조회 경계에서 UTC 기준으로 변환 |
| `ZonedDateTime`, `OffsetDateTime` | 시간대 또는 오프셋을 포함한 날짜와 시각 | 현재 만료 판단에는 사용하지 않음 |

`Instant`는 지역 시간대 자체를 저장하지 않습니다. UTC 기준 문자열로 표현할 수 있지만, DB에 어떤 형태로 저장할지까지 타입이 자동으로 결정하지는 않습니다. 저장 규칙은 [DB 시각 매핑](DB-스키마와-시각-매핑)에서 따로 정합니다.

### 도메인 규칙

현재 `ShortenUrl`의 시각 필드는 `expiresAt` 하나입니다. `deletedAt`은 없습니다.

```java
public boolean isAvailable(Instant now) {
    return expiresAt == null || expiresAt.isAfter(now);
}
```

| 조건 | 결과 |
|---|---|
| `expiresAt == null` | 만료 없이 사용 가능 |
| `now < expiresAt` | 사용 가능 |
| `now == expiresAt` | 사용 불가 |
| `now > expiresAt` | 사용 불가 |

도메인은 현재 시각을 직접 읽지 않고 인자로 받습니다. 서비스는 리다이렉트 요청마다 이 규칙을 확인하고, 사용 불가이면 예외를 던집니다. 링크 정보 조회에는 이 제한을 적용하지 않습니다.

### 만료 시각 계산

```java
Integer expiresInDays = request.expiresInDays();
Instant expiresAt = expiresInDays == null
        ? null
        : clock.instant().plus(Duration.ofDays(expiresInDays));
```

- 필드를 생략하거나 `null`이면 만료 없음입니다. 기본 30일을 적용하지 않습니다.
- 값이 있으면 DTO의 `@Min(1)`, `@Max(365)`로 범위를 검증합니다.
- 하루는 생성 시점부터 24시간입니다. 어느 지역의 자정까지인지를 계산하지 않습니다.
- 입력은 일수지만 저장과 판단은 정확한 시점으로 처리합니다.

### 응답과 화면 표시

`ShortenUrlResponse`는 `Instant expiresAt`을 반환합니다. 컨트롤러 테스트에는 `2026-01-08T00:00:00Z` 같은 ISO 8601 UTC 문자열을 기대하는 검증과, 만료가 없을 때 `null`을 기대하는 검증이 작성되어 있습니다.

웹 화면은 이 값을 JavaScript `Date`로 읽고 브라우저의 시간대에 맞춰 표시합니다. 서버의 만료 판단과 화면의 남은 시간 표시는 각각 서버 시계와 사용자 기기 시계에 의존합니다. 최종 접속 허용 여부는 서버에서 결정합니다.

## 2. `Clock` 빈 주입

`BrevletApplication`에서 시계를 등록합니다.

```java
@Bean
public Clock clock() {
    return Clock.systemUTC();
}
```

서비스는 생성자에서 `Clock`을 받고, 만료 시각 계산과 접속 시 판단에 `clock.instant()`를 사용합니다. 실제 시계를 코드 안에서 직접 읽는 대신 이 의존성을 주입하면 테스트에서 시계를 교체할 수 있습니다.

`systemUTC()`는 시계의 시간대를 UTC로 지정합니다. `Instant`는 같은 순간이면 시간대와 관계없이 같은 값이고, 이 시계로 지역 날짜와 시각을 계산할 경우에는 UTC가 기준이 됩니다.

## 3. 현재 작성된 테스트

### 도메인 테스트

`ShortenUrlTest`는 `isAvailable`에 시점을 직접 전달해 만료 없음, 만료 1나노초 전, 정확한 만료 시각, 만료 이후를 확인합니다.

### 서비스 테스트

`ShortenUrlServiceTest`는 Spring 컨텍스트 없이 서비스를 직접 생성하고 `MutableClock`을 생성자로 전달합니다. `@TestConfiguration`으로 등록하는 방식은 현재 사용하지 않습니다.

```java
clock = new MutableClock(NOW);
service = new ShortenUrlService(repository, generator, clock);

// 시간이 흐른 상황을 실제 대기 없이 구성
clock.advance(Duration.ofDays(2));

// 정확한 만료 시각으로 이동
clock.setInstant(NOW.plus(Duration.ofDays(1)));
```

작성된 시나리오는 만료 시각 계산, 영구 링크, 만료 경계, 만료 후 차단과 횟수 유지, 만료된 링크의 정보 조회입니다. 서비스 테스트는 인메모리 저장소를 사용하므로 MySQL 시각 정밀도까지 검증하지는 않습니다.

## 4. 남은 검토

- `Instant`의 나노초와 DB `DATETIME(6)`의 마이크로초 차이를 저장 전 절단으로 통일할지 검토합니다. 현재 절단 코드는 없습니다.
- 실제 MySQL 저장·조회 후 경계 판단이 의도와 일치하는지 통합 테스트가 필요합니다.
- 서버를 여러 대로 늘리는 경우 서버 간 시계 차이도 검토해야 합니다.
