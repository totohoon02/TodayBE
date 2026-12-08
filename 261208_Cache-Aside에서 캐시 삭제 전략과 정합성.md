Q. 질문

> 조회가 많은 상품 정보를 Redis에 Cache-Aside 방식으로 캐싱하고 있습니다. 상품 가격을 수정할 때 캐시 값을 새 값으로 덮어쓰지 않고 캐시를 삭제하는 방식을 많이 쓰는데, 그 이유는 무엇인가요? 그리고 이 방식에서도 남는 정합성 문제와 이를 줄이는 방법을 설명해 주세요.

질문 의도

> 캐시와 DB는 서로 다른 저장소라 한 트랜잭션으로 묶을 수 없다는 점을 이해하는지 확인합니다. 동시 요청에서 쓰기 순서가 어떻게 꼬이는지 구체적으로 설명할 수 있는지, 그리고 TTL·커밋 이후 삭제처럼 실무에서 쓰는 완화책을 근거와 함께 말할 수 있는지를 봅니다.

---

# Cache-Aside

- 앱이 캐시와 DB를 직접 관리하는 캐싱 전략
- 캐시를 먼저 확인하고 없으면 DB에 조회, 저장

```java
@Service
@RequiredArgsConstructor
public class MemberService {

    private final MemberRepository memberRepository;
    private final RedisTemplate<String, Member> redisTemplate;

    public Member findMember(Long id) {
        String key = "member:" + id;

        // 1. 캐시 조회
        Member member = redisTemplate.opsForValue().get(key);

        if (member != null) {
            return member;
        }

        // 2. 캐시 미스 발생 시 DB 조회
        member = memberRepository.findById(id)
                .orElseThrow();

        // 3. 캐시 저장 (TTL 10분)
        redisTemplate.opsForValue()
                .set(key, member, Duration.ofMinutes(10));

        return member;
    }
}
```

### 캐시 삭제

- 동시성 문제 감소: DB 수정 순서와 캐시 갱신 순서가 달라져 과거 데이터가 최신 데이터를 덮어쓰는 문제 방지
- DB를 유일한 데이터 원본으로 유지: 캐시 삭제 후 다음 조회 시 DB에서 최신 데이터를 조회하여 캐시에 적재
- 데이터 정합성 향상: DB 트랜잭션 커밋 이후 캐시를 삭제하여 커밋되지 않은 데이터로 인해 기존 값이 다시 캐싱되는 문제 감소
- 불필요한 캐시 갱신 방지: 수정 이후 조회되지 않는 데이터까지 캐시에 저장할 필요 없음

### 캐시 정합성 유지 방법

- DB 커밋 이후 캐시 삭제: 커밋 이전에 캐시를 삭제하면 다른 요청이 DB의 기존 값을 조회하여 다시 캐싱할 수 있으므로 커밋 이후 삭제
- TTL 설정: 데이터 불일치가 발생하더라도 일정 시간이 지나면 캐시를 만료시켜 최신 데이터로 갱신
- Delayed Double Delete: 캐시 삭제 이후 일정 시간을 두고 다시 삭제하여 과거 데이터가 재적재되는 문제 완화
- 분산 락: 동일한 데이터에 대한 수정과 캐시 적재가 동시에 실행되지 않도록 제어
- Transactional Outbox: DB 수정과 캐시 삭제 이벤트를 동일한 DB 트랜잭션에 기록하여 캐시 삭제 실패 시 재시도
