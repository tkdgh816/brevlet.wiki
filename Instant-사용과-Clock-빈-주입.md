## 목표

만료 시각을 UTC로 다루고, 현재 시각을 코드 곳곳에서 직접 읽지 않도록 `Clock`을 주입해 테스트 가능한 구조로 만든다.

## 1. 만료 시각은 `Instant`

### 선택 이유
| 타입 | 평가 |
|---|---|
| `Instant` | 타임존이 없는 "시점"이다. UTC로 저장한다는 요구사항이 타입 자체로 지켜진다. |
| `LocalDateTime` | 타임존 정보가 없어서 "어느 기준인가"를 코드 약속에 의존한다. 서버 타임존이 바뀌면 조용히 틀어진다. |
| `ZonedDateTime`, `OffsetDateTime` | 사용자 타임존을 보여줘야 할 때 쓰는 타입이다. 여기서는 불필요하다. |
| `long`(epoch) | 동작은 하지만 가독성이 떨어지고 DB 날짜 함수를 쓰기 불편하다. |

`Instant`는 `Clock.instant()`의 반환 타입과 같아서 변환 없이 비교할 수 있고, JSON으로는 `2026-11-21T00:00:00Z`처럼 ISO 8601 UTC 문자열이 된다.

### 도메인에서의 사용
`ShortenUrl`은 `expiresAt`, `deletedAt`을 `Instant`로 가진다.

```java
public boolean isAvailable(Instant now) {
    return deletedAt == null && expiresAt.isAfter(now);
}
```

- 사용 가능 조건은 "삭제되지 않았고, 만료 시각이 현재보다 이후"다.
- 따라서 `now == expiresAt`인 순간도 이미 사용 불가다. 경계값 테스트에서 "정확히 만료 시각"의 결과를 이 기준으로 고정해야 한다.
- 현재 시각을 도메인이 직접 읽지 않고 인자로 받는다. 도메인은 시계를 모르는 순수한 로직이 된다.

### 만료 시각 계산
만료 기간은 "일 단위 정수"로 받고, 서비스가 계산한다.

```java
int expiresInDays = request.expiresInDays() == null
        ? DEFAULT_EXPIRES_IN_DAYS            // 30
        : request.expiresInDays();
Instant expiresAt = clock.instant().plus(Duration.ofDays(expiresInDays));
```

- 요청 필드가 `null`이면 기본값, 값이 있으면 그 값을 쓴다. 범위(1~365)는 DTO의 `@Min`/`@Max`가 400으로 막는다.
- 단위를 일로 정한 이유: 공유용 링크라 몇 분짜리 만료는 의미가 적고, "1일, 7일, 30일" 같은 선택지가 직관적이다. 입력은 일 단위지만, 저장과 비교는 정확한 `Instant`다. 날짜(일)로만 비교하면 "어느 타임존의 자정인가"가 모호해지고 만료 시점이 들쑥날쑥해진다.

### 응답
`ShortenUrlResponse`가 `Instant expiresAt`을 그대로 담는다. 별도 포맷 코드 없이 ISO 8601 UTC 문자열로 직렬화되는 것이 장점이다. (직렬화 기본 설정은 확인 필요)

## 2. `Clock`을 빈으로 주입

### 왜 `Instant.now()`를 직접 쓰지 않나
`Instant.now()`는 실제 시계를 읽어서 시간이 흐르는 시나리오를 테스트할 수 없다. 만료 직전/직후, 하루가 지난 뒤의 동작을 확인하려면 시간을 우리가 정할 수 있어야 한다. `Clock`을 주입하면 테스트에서 시간을 고정하거나 앞으로 보낼 수 있다.

### 빈 등록
Spring Boot는 `Clock` 빈을 자동으로 만들어 주지 않는다. 등록하지 않으면 "Clock 타입의 빈이 없다"는 오류가 난다. 현재는 `BrevletApplication`에 등록했다.

```java
@Bean
public Clock clock() {
    return Clock.systemUTC();
}
```

- `systemUTC()`로 의도를 드러낸다. `Instant` 결과는 타임존과 무관하지만, 나중에 `LocalDateTime.now(clock)` 등을 쓸 때 서버 타임존의 영향을 받지 않는다.
- 개발 중에는 고정 시간(`Clock.fixed(...)`)으로 바꿔 끼워 확인할 수 있게 해 두었다. 이 방식은 빠르지만 코드를 수정해야 해서, 테스트에서는 별도 구성이 낫다.
- 설정을 따로 분리하고 싶다면 `@Configuration` 클래스로 옮길 수 있다. 컴포넌트 스캔 범위 안에 두어야 한다.

### 주입
생성자 주입을 쓴다.

```java
public ShortenUrlService(ShortenUrlRepository repo, ShortenUrlKeyGenerator gen, Clock clock) { ... }
```

서비스가 시각이 필요한 모든 곳에서 `clock.instant()`를 쓴다. 생성, 리다이렉트 판단, 삭제 시각 기록이 모두 같은 시계를 본다.

## 3. 테스트에서의 활용 (계획)

- **단위 테스트**: `Clock.fixed(Instant.parse("2026-11-14T00:00:00Z"), ZoneOffset.UTC)`를 생성자에 직접 넘긴다.
- **만료 직전/직후 판단**: `isAvailable`이 `Instant`를 받으므로 기준 시각 -1초, 정확히 만료 시각, +1초를 바로 넣어 본다.
- **시간 경과 시나리오**: 시간을 앞으로 움직일 수 있는 테스트용 `Clock`(변경 가능한 구현)을 `@TestConfiguration`으로 등록한다.
- **스케줄러**: 정리 로직을 서비스 메서드로 분리해 두고, `@Scheduled`를 거치지 않고 직접 호출한다.

## 4. 알아둘 점

- `now`는 한 번만 구해서 재사용한다. `Instant.now()`를 여러 번 부르면 생성 시각과 만료 시각의 기준이 미세하게 어긋난다.
- DB는 나노초 대신 마이크로초(`DATETIME(6)`)까지만 저장한다. 저장 후 읽은 값이 달라질 수 있어, 비교 테스트에서는 정밀도를 맞춘다. (MySQL 페이지에서 자세히 다룬다)
- 서버 여러 대에서 시계가 어긋나면 같은 시각을 서로 다르게 볼 수 있다. 지금은 단일 인스턴스라 고려하지 않는다.

## 5. 남은 고민 / 확인 필요

- `Instant`의 JSON 직렬화 형식 (Spring Boot 4의 Jackson 기본 동작)
- 경계 해석: `now == expiresAt`일 때 만료로 보는 현재 기준이 요구사항("만료 시각 이후")과 일치하는지
- 테스트용 `Clock` 구성 방식 (`@TestConfiguration`과 변경 가능한 `Clock`)