# Spring JDBC에서 JPA로 전환한 과정

기존 단축 링크의 목적지와 만료 시각, 누적 조회 수를 보존하면서 데이터 접근 방식을 JPA로 바꾸는 것이 목표였습니다. 처음에는 조회만 JPA로 옮기고 생성과 횟수 갱신에는 JDBC를 유지하는 방안도 검토했습니다. 최종 구현에서는 SQL·JPQL 문자열을 직접 작성하지 않고 세 연산을 모두 JPA로 처리했습니다. 전환 범위와 완료 기준은 [이슈 #3](https://github.com/tkdgh816/brevlet/issues/3)에 기록했습니다.

## 새 링크를 만들 때 왜 `save()`를 쓰지 않았을까?

Brevlet의 8자리 단축 키는 서비스가 저장 전에 생성합니다. 이 때문에 방금 만든 엔티티에도 이미 문자열 `@Id`가 있습니다. 현재처럼 `@Version`이 없는 엔티티를 Spring Data JPA의 기본 `save()`에 넘기면, ID가 있으므로 `merge()` 경로를 탑니다. 같은 키의 행이 있으면 새 요청의 목적지와 만료 시각, 초기 조회 수 0이 기존 링크에 반영될 수 있습니다. `saveAndFlush()`로 바꿔도 신규 여부를 판단하는 규칙은 같습니다.

| 대화에서 검토한 방법 | 선택할 때 고려한 점 |
|---|---|
| 서비스에서 `existsById()`를 확인하고 저장 | 두 요청이 같은 키를 조회하면 둘 다 빈 결과를 볼 수 있습니다. 일반 조회와 저장을 트랜잭션으로 묶어도 먼저 조회한 요청이 그 키를 예약하지는 않습니다. |
| `Persistable.isNew()`와 `saveAndFlush()` 사용 | 직접 할당한 ID로도 INSERT를 선택하게 할 수 있습니다. 엔티티가 생성 직후인지, 이미 저장·조회됐는지 추적하는 상태가 추가됩니다. |
| `EntityManager.persist()`로 삽입 시도 | 링크 발급이 항상 새 행 생성이라는 계약을 그대로 표현할 수 있어 이 방법을 채택했습니다. 중복 여부는 DB 기본 키 제약이 판정합니다. |

도메인 저장소의 메서드도 `save()`에서 `create()`로 바꿨습니다. 서비스가 요구하는 동작은 “키가 비어 있으면 새 링크를 만들고, 이미 사용 중이면 기존 링크를 보존하고 실패한다”입니다. `DatabaseShortenUrlRepository.create()`는 다음과 같이 구현합니다.

```java
@Transactional
public void create(ShortenUrl shortenUrl) {
    try {
        entityManager.persist(ShortenUrlEntity.from(shortenUrl));
        entityManager.flush();
    } catch (ConstraintViolationException ex) {
        if (ex.getKind() == ConstraintViolationException.ConstraintKind.UNIQUE) {
            throw new ShortenUrlKeyConflictException("이미 존재하는 단축 URL 키입니다.");
        }
        throw ex;
    }
}
```

`flush()`는 INSERT를 이 메서드 안에서 실행하게 합니다. 덕분에 커밋 시점까지 기다리지 않고 충돌을 도메인 예외로 바꿀 수 있습니다. 현재 테이블에서 유일성을 강제하는 제약은 단축 키 기본 키 하나이므로 Hibernate가 `UNIQUE`로 분류한 경우만 재시도 대상으로 삼습니다. `test` 프로필의 인메모리 저장소는 `ConcurrentHashMap.putIfAbsent()`로 같은 생성 계약을 지킵니다.

## 재시도 트랜잭션은 서비스와 저장소 중 어디에 둘까?

판단 기준은 **실패했을 때 어디까지 되돌려야 하는가**였습니다. 생성은 키 하나의 저장 시도, 리다이렉트는 링크 접속 한 건이 그 단위입니다.

| 진입 메서드 | 트랜잭션 경계와 결과 |
|---|---|
| `ShortenUrlService.generateShortenUrl()` | 서비스의 재시도 루프는 트랜잭션 밖에 두고 저장소의 `create()`에 `@Transactional`을 붙였습니다. 첫 키가 충돌하면 그 호출만 롤백되고 서비스는 다음 키로 새 트랜잭션을 시작합니다. 최초 시도를 포함해 5번 모두 충돌하면 `KeyGenerationFailedException`을 던집니다. |
| `ShortenUrlService.getOriginalUrlByKey()` | 서비스의 `@Transactional`이 조회, 만료 판단, 횟수 증가를 묶습니다. 없는 링크는 404, 만료된 링크는 410으로 끝나고, 사용 가능한 링크만 횟수를 증가시킨 뒤 302로 이동합니다. |
| `ShortenUrlService.getShortenUrlInfoByKey()` | `@Transactional(readOnly = true)`로 링크 정보를 읽습니다. 만료된 링크도 조회할 수 있고 조회 수는 그대로입니다. |

생성 루프 전체에 기본 전파 방식의 `@Transactional`을 붙이면 첫 충돌로 롤백 대상이 된 트랜잭션에 다음 시도도 참여할 수 있습니다. 현재 HTTP 생성 경로에는 바깥 트랜잭션이 없으므로 저장소 호출마다 기본 전파 방식으로 새 시도를 시작할 수 있습니다.

## SQL을 직접 쓰지 않고도 동시 접속을 한 건씩 셀 수 있을까?

조회 수가 10일 때 두 요청이 모두 10을 읽고 엔티티 필드를 11로 바꾸면, 두 번 접속해도 최종 값은 11이 될 수 있습니다. 첫 조회에 `@Lock(PESSIMISTIC_WRITE)`를 걸어 요청을 차례로 처리하는 방안도 검토했습니다. 필요한 연산은 한 행의 숫자 증가이므로, 기존 JDBC의 `redirect_count = redirect_count + 1`을 JPA Criteria로 표현했습니다.

`JpaShortenUrlRepository`는 조회용 `JpaRepository`와 Criteria 갱신용 `JpaSpecificationExecutor`를 상속합니다. 다음은 `DatabaseShortenUrlRepository.increaseRedirectCount()`에서 갱신할 행과 값을 지정하는 부분입니다.

```java
long updatedRows = jpaShortenUrlRepository.update((root, update, builder) -> {
    var key = Expressions.path(root, ShortenUrlEntity::getShortenUrlKey);
    var count = Expressions.path(root, ShortenUrlEntity::getRedirectCount);
    update.set(count, builder.sum(count, 1L));
    return builder.equal(key, shortenUrlKey);
});
```

리다이렉트에는 목적지와 만료 시각을 읽는 조회가 한 번 있습니다. 이후 카운터 갱신은 UPDATE 한 번이며, DB가 해당 행의 현재 값에 1을 더합니다. 10에서 시작해 두 요청이 모두 커밋되면 결과는 12입니다. 갱신된 행이 0개이면 저장소는 `ShortenUrlNotFoundException`을 던집니다. Criteria 갱신은 앞서 읽은 엔티티의 필드 값을 자동으로 갱신하지 않지만, 이 경로에서 서비스가 반환하는 값은 원본 URL입니다.

인메모리 구현에서는 `computeIfPresent()` 안에서 기존 횟수에 1을 더한 `ShortenUrl`을 만들어 교체합니다. 같은 키의 현재 값을 읽고 교체하는 과정이 하나의 맵 연산이 됩니다.

## 기존 MySQL 테이블과 도메인 모델은 어떻게 유지했나?

도메인 모델 `ShortenUrl`은 만료 여부를 판단하고, 별도의 `ShortenUrlEntity`가 기존 `shorten_urls`에 매핑됩니다. 저장 시 `from()`이 도메인을 엔티티로 바꾸고, 조회 시 `findById(key).map(ShortenUrlEntity::toDomain)`이 `ShortenUrl.restore()`로 누적 횟수까지 복원합니다.

| 기존 데이터 | JPA에 반영한 규칙 |
|---|---|
| 단축 키와 원본 URL | 키에는 `@JdbcTypeCode(SqlTypes.CHAR)`와 길이 8, URL에는 길이 2,048을 지정했습니다. MySQL DDL의 `ascii_bin`은 키의 대소문자를 구분합니다. |
| 만료 시각 | 도메인은 `Instant`, 엔티티는 `LocalDateTime`을 사용합니다. 양방향 변환에 `ZoneOffset.UTC`를 명시하고 `null`은 영구 링크로 유지합니다. 소수 초 정밀도 6은 MySQL의 `DATETIME(6)`, H2의 `TIMESTAMP(6)`에 대응합니다. |

초기 검토에서는 공통 `ddl-auto: create`가 MySQL에서도 기존 테이블을 다시 만들 수 있다는 문제가 있었습니다. 최종 설정은 `ddl-auto: validate`로 기존 스키마와 엔티티 매핑을 검사합니다. **초기 테이블을 누가 만드는지**는 프로필별로 나눴습니다.

| 프로필 | 저장소와 초기화 |
|---|---|
| `h2` (기본) | 메모리 DB에 `schema-h2.sql`을 실행한 후 JPA 매핑을 검사합니다. 외부 DB 없이 실제 DB 저장소를 실행할 수 있습니다. |
| `mysql` | 공통 `spring.sql.init.mode=never`를 사용합니다. 빈 DB에는 `schema.sql`을 한 번 적용하고, 기존 DB에서는 준비된 테이블로 시작합니다. |
| `test` | DataSource 자동 설정을 제외하고 자바 맵 기반 `InMemoryShortenUrlRepository`를 사용합니다. |

## 무엇을 테스트로 확인했나?

| 검증 대상 | 확인한 동작 |
|---|---|
| `ShortenUrlServiceTest` · 인메모리 | 생성기가 충돌한 키 다음에 새 키를 반환하면 새 링크가 발급됩니다. 5번 모두 충돌하면 생성에 실패합니다. |
| `DatabaseShortenUrlRepositoryTest` · H2, 6개 | 중복 생성이 실패한 뒤 기존 목적지·만료 시각·조회 수가 유지됩니다. UTC 시각은 DB 컬럼과 다시 읽은 도메인 값 양쪽에서 마이크로초까지 확인합니다. 영구 링크의 `null`, 없는 키의 빈 조회 결과, 지정한 링크만 증가하는 동작, 없는 키 증가 시 예외도 확인합니다. |
| `ShortenUrlRedirectConcurrencyTest` · H2, 실제 HTTP | 조회 수가 0인 링크 한 개에 작업 20개가 동시에 요청을 보냅니다. 리다이렉트를 따라가지 않고 응답 20개 각각의 `302`와 `Location`을 확인한 뒤, 서비스를 통해 다시 읽은 횟수가 정확히 20인지 검사합니다. |

2026년 11월 25일 H2 프로필로 전체 테스트 39개가 통과했습니다. MySQL의 기존 데이터가 들어 있는 테이블로 기동하는 과정, 실제 `ascii_bin` 비교와 MySQL에서의 동시 요청은 이 실행의 검증 범위 밖입니다.
