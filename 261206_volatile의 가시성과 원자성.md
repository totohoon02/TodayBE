Q. 질문

> Java에서 volatile 키워드는 왜 필요한가요? 그리고 여러 스레드가 volatile int 필드에 count++를 실행하면 값이 누락될 수 있는데, 그 이유와 해결 방법을 설명해 주세요.

질문 의도

> volatile을 "스레드 안전하게 만드는 키워드"로 외우고 있는지, 아니면 가시성(visibility)과 원자성(atomicity)이 서로 다른 문제라는 것을 이해하고 있는지 확인합니다. 싱글톤 Bean의 필드처럼 여러 요청 스레드가 같은 값을 공유하는 상황은 실무에서 자주 만나므로, 상황에 맞는 도구(volatile, Atomic 클래스, synchronized)를 고를 수 있는지도 봅니다.

---

# volatile

- 멀티 스레드 환경에서 변수의 가시성을 보장하기 위한 키워드
- 한 스레드가 공유 변수의 값을 변경했을 때, 다른 스레드가 그 변경된 값을 확인할 수 있는 특성

```java
public class VolatileExample {

    private static volatile boolean running = true;

    public static void main(String[] args)
            throws InterruptedException {

        // 워커 스레드
        Thread worker = new Thread(() -> {
            while (running) {
                // 작업 수행
            }

            System.out.println("작업 종료");
        });

        worker.start();

        Thread.sleep(1000);

        running = false;
    }
}
```

- 메인 스레드 -> 1초 후 `running = false;` 실행
- 워커 스레드 -> 루프문 실행
- `volatile`이 없으면 워커 스레드가 값의 변경을 인식하지 못해 무한 루프 발생

### 동시성 문제

```java
private volatile int count = 0;

public void increment() {
    count++;
}
```

- 두 스레드가 동시에 `count++` 실행
- 기대 값 = 2, 실제 값 = 1
- 읽기 -> 증감 -> 저장이 원자적으로 실행되지 않는다.
- 단일 읽기, 쓰기만 보장이 됨.

> volatile은 다른 스레드가 변경한 값을 확인해야 하는 공유 변수에 사용하는 키워드.
