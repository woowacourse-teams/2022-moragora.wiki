> 2022.07.28(목)일 기준으로 작성된 Repository 컨벤션입니다

- Hibernate구현체를 바로 사용하지 않고 Spring이 추상화한 JPA Interface를 사용합니다.

## JpaRepository와 Repository

**`Repository`를 사용합니다**

이유는 사용하지 않는 메서드를 호출하는 것을 방지하기 위함 (ex. deleteAll)

000p

## 테스트 코드

- `save`, `delete`, `deleteAll` 를 굳이 테스트 하지 않음
- `find__by__Id` 등의 `where` 조건문이 단순한 쿼리에 대해서는 테스트를 권장
- `find__by__IdInAnd__Not` 등의 조건문이 복잡하거나 실제 쿼리가 예상하기 안 좋은 쿼리는 테스트를 권장
