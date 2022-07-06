# Convention
## 공통
- 파라미터 및 변수에 final을 붙인다.
    - Annotation과 함께 사용 시 Annotation 다음에 붙인다.
- 메서드 순서는 다음과 같다. 
```java
public class ClassName {
    // private static final
    // 상수
    // 클래스 변수
    // 인스턴스 변수
    // 생성자
    // 팩토리 메서드
    // 일반 메서드 (1. public 모두 위로, private 모두 밑으로, 2. 호출 순서)
    // getter, setter
    // equals, hashCode, toString
}
```

## Production
- Lombok Annotation을 붙일 때, 실제 method 작성 순서대로 사용한다.
    - `ex) NoArgs -> Getter -> Setter`
- JPA Annotation은 최상단에 위치하며 (Entity -> Table -> ...) 순서로 사용한다.
- `@Transactional(readOnly = true)`를 클래스 레벨에 붙이고 변경이 필요한 메서드에서만 재정의한다.

## Test
- 인수테스트에서는 AssertThat보다 RestAssured Library 활용을 권장한다.