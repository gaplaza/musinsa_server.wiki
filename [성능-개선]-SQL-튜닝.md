# [성능 개선] SQL 튜닝

## 한 줄 요약
인덱스 추가와 인메모리 캐싱으로 불필요한 I/O를 제거하여, 배치 처리 시간을 16.59초에서 7.14초로 약 57% 개선했습니다.

#### 성능 최적화 결과
||Latency|Througput|
|---|---|---|
|변화|16.59s → 7.14s (57% 감소)|동일 시간 내 처리량 약 2.3배 향상|


---

## 1. 인덱스 누락 문제

### 문제 발견

JDBC 마이그레이션 후 성능 테스트를 진행하던 중, READ 단계에서 예상보다 느린 처리 시간을 확인했습니다. EXPLAIN으로 실행 계획을 확인해보니 풀 테이블 스캔이 발생하고 있었습니다.

```sql
EXPLAIN
SELECT *
FROM payment
WHERE payment_status = 'APPROVED'
  AND settled_at IS NULL
ORDER BY payment_id
LIMIT 1000;
```

원인은 단순했습니다. 이미 다른 테이블에는 모두 인덱스를 추가한 상황이었는데, 아키텍처를 변경하면서 새로 추가했던 `settled_at` 컬럼에는 인덱스가 없었습니다.

### 해결

```sql
CREATE INDEX idx_payment_status_settled ON payment(payment_status, settled_at);
```

### 결과
<img width="632" height="369" alt="image" src="https://github.com/user-attachments/assets/3013666b-7209-414c-b606-de9f09a04fc9" />
<br><br>

| 구분 | 처리 시간 |
|------|-----------|
| Before | 16.59초 |
| After | 16.20초 |
| 개선 | 0.39초 단축 |

측정 결과, 생각보다 개선 폭이 크지 않아서 다른 병목 지점이 있을 것으로 판단하고 추가 분석을 진행했습니다.

---

## 2. N+1 문제

### 원인

Grafana 모니터링에서 Chunk 간 168ms의 갭이 발생하는 것을 확인했습니다.

```
20:42:10.871 [Writer] Chunk 저장 시작
20:42:10.960 [Writer] Chunk 완료 - 89ms
20:42:11.128 [Writer] Chunk 저장 시작 ← 168ms 차이
```

슬로우 쿼리를 의심하고 쿼리 수를 확인해보았습니다.

<img width="113" height="202" alt="image" src="https://github.com/user-attachments/assets/b78a33c3-95fa-4477-bd91-cbeeb320d77d" />
<br> 위 로그를 정리하면 아래와 같습니다. <br>

```
Queries: 19      (초기)
Queries:66625   (처리 중)
Queries: 100916  (처리 완료)
```

50,000건 처리에 약 10만 개의 쿼리라면 건당 2개꼴입니다. 코드를 확인해보니 MVP 당시 작성했던 수수료 계산 로직에서 매 건마다 PG 수수료 정책을 DB 조회하고 있었습니다.

```java
// Before: 매 건마다 DB 조회
public BigDecimal calculate(Payment payment) {
    PgFeePolicy policy = pgFeePolicyRepository
        .findByProviderAndMethod(payment.getPgProvider(), payment.getPaymentMethod());
    return payment.getAmount().multiply(policy.getFeeRate());
}
```

### 해결

PG 수수료 정책은 당분간 변경 계획이 없는 데이터였습니다. 그래서 애플리케이션 시작 시점에 전체 정책을 메모리에 캐싱하도록 변경했습니다.

```java
// After: 캐시에서 조회
public BigDecimal calculate(Payment payment) {
    PgFeePolicy policy = findFromCache(payment.getPgProvider(), payment.getPaymentMethod());
    return payment.getAmount().multiply(policy.getFeeRate());
}
```

### 결과

<img width="271" height="209" alt="image" src="https://github.com/user-attachments/assets/18013611-c6e3-4056-9154-c8f211859208" />
<br> BEFORE & AFTER <br>

| 구분 | 처리 시간 | 쿼리 수 |
|------|-----------|---------|
| Before | 16.20초 | ~108,000 |
| After | 7.14초 | ~19 |
| 개선 | 9.06초 단축 (56%) | 99.98% 감소 |

---

## 3. 회고

### 인덱스 설계
인덱스는 컬럼 추가 시점에 꼭 함께 검토해야 하며, 쿼리 패턴을 고려한 설계가 데이터 모델링에 필수적임을 깊이 깨달았습니다.

### 지표 기반 분석
실행 시간뿐만 아니라, 쿼리 실행 수를 지표화하여 N+1 문제와 같은 근본적인 성능 병목을 수치로 파악한 것이 문제 해결에 도움이 되었습니다. 

### 캐싱 전략
데이터의 크기, 변경 주기, 조회 빈도를 분석하여 인메모리 캐싱의 타당성을 검토하고 적용했습니다. PG 수수료 정책은 데이터 크기가 작으며 변경 빈도가 낮고, 조회 빈도가 높아 인메모리 캐싱이 적합하다고 생각했습니다.

---

## 최종 결과

| 단계 | 처리 시간 | 개선 |
|------|-----------|------|
| 베이스라인 | 16.59초 | - |
| 인덱스 추가 | 16.20초 | 0.39초 ↓ |
| 인메모리 캐싱 | 7.14초 | 9.06초 ↓ |
| **총 개선** | **7.14초** | **57% 감소** |