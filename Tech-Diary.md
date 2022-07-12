### Project 생성

- Spring boot (2.6.9)
- Spring Data JPA

### .gitignore Issue

- ignore 설정이 다 추가되지 못한 상태에서 PR이 merge된 상황
- 올라가지 않아야 할 파일이 업로드 되어 원격 repo와 local repo 충돌 발생
- ignore 수정 후 원격 repo에 반영
- 원격 repo에서 불필요한 파일 제거

### upstream과 origin 동기화

- squash merge 후 commit 내역 충돌
    - branch 만들지 않고 develop branch에서 바로 commit 해서 origin/develop과 upstream/develop이 commit 내역 상이
- upstream의 develop branch로 rebase한 후 force push하여 해결

### ★★★ `upstream` 과 `origin` 이 다른 경우 해결법

- `bug fix` 를 위할지라도 `hotfix` 브랜치를 파서 해결한다
- 이유:  `upstream`과 `origin` 의 커밋(글자일지라도)내역이 다르면 다른 버전으로 취급되는 것으로 보임
- 그러나 사실 문제될건 develop으로 바로 푸시한 `팀원 A` 의 fork 프로젝트만 문제되는 것으로 생각된다
    - 다른 팀원은 그저 `upstream`을 `fetch & merge` 하기만 하면 된다

## Test 작성

### 인수테스트

- AssertThat보다 RestAssured Library 활용
- 변수 선언시 final 붙이기

### 통합 vs Mocking

- Controller 통합, Service Mocking VS Service 통합, Controller Mocking
    - Service에 logic이 많기 때문에 통합? 오히려 분리?
    - Service의 역할? Transaction 단위 관리
        - **Transaction 단위 보장**에 대한 Test는 통합 테스트에서만 가능 - 더 생각해보기
        - Service Test에서 Dao를 mocking한다면 Transaction 원자성에 대한 test가 누락
    - 어디선가 통합테스트를 해야 한다, 지나치게 끝단에서 한다면 오히려 Controller Test가 너무 많은 것을 검증하고 있게 된다
    - Controller의 주 관심사 - 요청과 응답(Service와 관련 없음)

### Dto 작성

- Annotation 붙일 때에는 실제 method 작성 순서대로
    - NoArgs, Getter, Setter
- 계층별 Dto?
    - 의존 방향에 대한 것 공감, 그러나 관리 포인트가 너무 많아짐
    - Controller와 Service에서 필요한 field가 달라지면 그 때 분리해도 늦지 않다
- Service의 return? (모라고라 주제로 딱이군)
    - Domain
        - front와 만나는 지점 = View라고 생각
        - View에게 보내주는 Dto를 Service가 가지고있다는 것은 View의 영향이 Service까지 미치고 있는 것 아닌지
        - 여러 도메인을 결합해서 view에 전달해야 한다면, 여러개의 Service 객체 또는 method를 호출해서 Controller에서 Dto 조립 해주면 됨
        - 만약 Api 수정이 일어나면 Dto가 수정되고 그 영향범위가 Service까지 닿는다, 그러나 Dto를 Controller에서만 사용한다면 Controller만 바뀜
    - Dto
        - Web계층까지 Domain을 보내주는 것은 위험
        - Controller에서 Domain method를 호출할 수 있는 여지 자체를 막아야 하는 것 아닌지
        - Api가 수정되는 상황이 일어나면, 그 때 계층별로 Dto를 분리해서 영향 범위를 격리하는 식으로 대처할 수 있다

## Memo

- Approve 하기 전에는 본인이 판단하기에 merge될 수 있을 때
- 본인 PR은 본인이 merge
- 우리 Issue는 왜 자동 close가 되지 않는가…ㅠ
- Issue 체크박스에서 Issue 분리해서 Close했을 때, checkbox도 같이 자동으로 체크되는것인지..?
    - BE는 PR다 따로 분리 안해도 checkbox 직접 체크해서 목록 관리 해줄 생각


## Try

## (philz) 꼭 2.6.9로…?..

1. 기본적으로 2.x 버전 밑의 케이스들은 취약점 존재함

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9016b3b4-f2bb-4187-816f-33dcc4a8d8a5/Untitled.png)

 예를들어 인메모리 url을 통해 코드 실행 공격을 할 수 있다 등등…

`user` 예약어를 못쓴다고..?

- 맞다 실제로 2.x 버전은 다 불가한것으로 보임

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f555075e-da07-487a-be05-e78f2314c089/Untitled.png)

해결: 두가지로 가능

1. 1.4.x 로 다운그레이드
    1. 기본으로 제공된 버전이 2.1.214 이기 때문에 찜찜한 느낌이 있다…
2. 최신버전 유지 및 `table 네임` 설정

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/800a5b7a-8942-4897-883e-53d1409809ca/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4dde840e-77b8-41b7-9744-c4b34072144a/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6b74abf4-847e-48c9-9139-77df5a484813/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/39d8b587-f4d3-4a28-a097-7f9cc7a56f11/Untitled.png)

- `h2(2.1.214)`, `mysql (8.x)` 에서 모두 통과한 것을 확인