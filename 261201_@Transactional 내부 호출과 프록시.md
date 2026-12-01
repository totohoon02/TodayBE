Q. 질문

> 같은 서비스 클래스 안에서 `@Transactional`이 없는 `public` 메서드가 `@Transactional`이 붙은 다른 메서드를 호출했더니, 중간에 예외가 나도 롤백되지 않았습니다. 왜 이런 일이 생기고, 어떻게 해결할 수 있나요?

질문 의도

> `@Transactional`을 "붙이면 동작하는 마법"이 아니라 프록시 기반 AOP로 이해하고 있는지 확인합니다. 트랜잭션이 어디서 시작되고 어떤 호출 경로에서만 적용되는지 설명할 수 있어야, 실무에서 롤백 누락이나 전파 속성이 무시되는 버그를 스스로 찾아낼 수 있습니다.

---

# 프록시 기반 AOP

- 원본 객체를 직접 호출하는 대신, 프록시 객체로 호출해 공통 기능을 추가하는 방식
- Controller -> Service (코드)
- Controller -> ProxyService (코드)

```java
@Service
public class MemberService {

    @Transactional
    public void save() {
        // 회원 저장
    }
}
```

- 이렇게 작성했지만

```java
// 프록시의 동작을 단순화한 가상 코드
public void save() {
    transaction.begin();

    try {
        target.save();
        transaction.commit();
    } catch (RuntimeException e) {
        transaction.rollback();
        throw e;
    }
}
```

- 이렇게 호출된다.

> 💡프록시에서 트랜잭션 시작/종료를 대신 처리

- 빈이 프록시 객체로 등록, 노출

```java
@Service
public class MemberService {

    public void register() {
        this.save();
    }

    @Transactional
    public void save() {
        // 회원 저장
    }
}
```

- 외부에서 `register()`를 호출해도 `save()`에 AOP가 적용되지 않는다.
- 어노테이션이 붙지 않은 `register()`는 프록시 대상이 아님.
- self-invocation(내부 호출) 문제

### AOP 적용 여부

| 조건                           | 트랜잭션 AOP 적용 |
| ------------------------------ | ----------------- |
| 클래스에 `@Transactional` 선언 | O                 |
| public 메서드에 선언           | O                 |
| private 메서드에 선언          | X                 |
| static 메서드에 선언           | X                 |
| final 메서드에 선언            | X                 |
| `new`로 직접 생성한 객체       | X                 |
| 동일 객체 내부에서 메서드 호출 | X                 |

```java
@Service
@Transactional
public class MemberService {

    public void save() {}       // 적용 O

    protected void update() {}  // 적용 O (CGLIB)

    private void delete() {}    // 적용 X

    public static void find() {} // 적용 X

    public final void read() {}  // 적용 X (CGLIB)
}
```

### CGLIB

- 런타임에 바이트코드를 생성하여 원본 클래스를 상속한 프록시 클래스를 만드는 라이브러리
- `private`, `static`, `final`은 오버라이딩이 불가능해 AOP 적용이 안됨.

### @Transactional

자세히 알아보기
클래스 단위 메서드 단위 뭐가 다른지
옵션같은거
