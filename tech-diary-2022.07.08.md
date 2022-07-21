> 무 좋은 날이다~~~ 설렌다 설레 뉴모라고라
> 

### 오늘의 칭찬크루

- `아스피`
    - dev 브랜치에서 개발할 뻔했는데 짚어줬다 (예리했다)
    - Service에서 Transaction을 걸자고 해줬다
        - 신동석이 미래다. 신동석 당신 정체가 뭐야?
- `필즈`
    - 모두 지쳐있는 타이밍에 사이다를 사줬다 너무 센스있다
    - Java 코드로 초기 데이터를 넣어주는 마법을 보여주었다 (찢었다)
        - 조성우가 미래다. 조성우 당신 정체가 뭐야?
- `쿤`
    - 공부할 수 있는 카페를 찾아냈다 (오졌다)
    - mapToLong이 Wrapper를 벗겨버리는 점을 찾아냈다
        - 홍동건이 미래다. 홍동건 당신 정체가 뭐야?

---

# Test

> 오늘은 일단 Acceptance만 작성~ 양심버려~
> 

---

# Prod

## Jpa 사용해서 초기 data 세팅하기

> 조성우가 미래다. 조성우 당신 정체가 뭐야.
> 

```java
import com.woowacourse.moragora.entity.Meeting;
import com.woowacourse.moragora.repository.MeetingRepository;
import org.springframework.context.ApplicationListener;
import org.springframework.context.event.ContextRefreshedEvent;
import org.springframework.stereotype.Component;

@Component
public class ApplicationRunner implements ApplicationListener<ContextRefreshedEvent> {

    private final MeetingRepository meetingRepository;

    public ApplicationRunner(final MeetingRepository meetingRepository) {
        this.meetingRepository = meetingRepository;
    }

    @Override
    public void onApplicationEvent(final ContextRefreshedEvent event) {
        meetingRepository.save(new Meeting());
    }
}

```

### User 조회 시 Select문 두번 뜨는 이유~

- 집가서 찾아볼 예정~!

### 유저 출결 update 시 반복문 내 query 있는 문제 (최적화 필요)

- spring의 기능을 통해 in절을 사용하게 할 수 있다 → 그러나 정렬이 안됨
- update query는 한번에 flush되는거 아닌가

---

# Git

---

## Memo

### Refactor

- test code에서 id 1로 하드코딩한거 수정 필요
- test 추가 필요
- updateAttendance 안에 indent 불_편