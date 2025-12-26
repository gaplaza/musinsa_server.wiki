# 한 줄 요약

Spring Batch 파티셔닝을 적용하여 배치 처리를 병렬화했습니다. <br> 파티션 분할과 ORDER BY 제거로 처리 시간을 7.07초에서 4.77초로 약 33% 개선했습니다.

---

# 파티셔닝
## 1. 파티셔닝 적용 배경

SQL 튜닝 이후 전체 처리 시간은 7.07초까지 줄어들었습니다. 각 Job의 소요 시간은 아래와 같았습니다.

- Creation Job: 5.43초 (76%)
- Aggregation Job: 1.64초 (24%)

문제의 핵심은 1초대에서 끝나는 Aggregation보다 Creation이 너무 오래 걸리는 것에 있었습니다. 모니터링 툴을 이용해 확인해보니 Creation 내에서 WRITE 작업이 대부분을 차지하고 있었습니다. <br>

<p align="center">
<img src="https://github.com/user-attachments/assets/18b425cd-7155-4d28-84d3-0b902f4e0e77" width="45%">
</p>

WRITE 병목을 해소하기 위해 파티셔닝으로 병렬 처리를 도입하기로 했고, 커넥션 풀은 HikariCP 권장 공식에 따라 17개로 설정한 뒤 시작했습니다.

### Spring Batch 파티셔닝 - 구현 방식

단일 JVM에서 멀티스레드 방식으로 구현했습니다. Master Step이 데이터를 여러 파티션으로 분할하고, 각 Worker 스레드가 할당받은 파티션을 병렬로 처리하게 하였습니다.

```
[Master Step]
     │
     ├── [Worker 0] partition0: payment_id 1~12,500
     ├── [Worker 1] partition1: payment_id 12,501~25,000
     ├── [Worker 2] partition2: payment_id 25,001~37,500
     └── [Worker 3] partition3: payment_id 37,501~50,000
```

---

## 2. 구현

### Partitioner 구현

Payment ID 범위를 기준으로 데이터를 균등 분할했습니다.
1. 처리 대상의 MIN/MAX payment_id 조회
2. ID 범위를 gridSize(4)로 균등 분할
3. 각 파티션에 minId, maxId 할당 (마지막 파티션은 나머지 전부 포함)

### Master Step 구성

```
gridSize: 4          # 4개 파티션
taskExecutor: 4개 스레드  # 4개 Worker
```

---

## 3. 파티셔닝의 트레이드오프

파티셔닝을 적용하면 모든 작업이 빨라질 것 같았지만, 실제로는 그렇지 않았습니다.<br>
오히려 줄이고자 했던 Creation의 WRITE 시간이 늘어났습니다.

<img width="564" height="203" alt="image" src="https://github.com/user-attachments/assets/f83a4b15-ec33-4713-b51e-cd585e69e462" />

경합이 있었나 싶어 확인해보니 그렇지는 않았습니다. <br>
<img width="580" height="205" alt="image" src="https://github.com/user-attachments/assets/75bb9f74-468b-45ad-9611-ed016c9cd6b6" />

하지만 분명 아래와 같이 전체적인 시간은 감소되었습니다. 

<img width="443" height="55" alt="image" src="https://github.com/user-attachments/assets/1a156f97-ea5b-46e6-9d2b-57573f62ffe2" />

<br><br> 이걸 보고 제가 내린 결론은, WRITE가 조금 늘어났지만 PROCESS와 READ의 감소분이 이를 상회하여 병렬화의 효과를 볼 수 있었다는 것입니다.<br> 정리하면 아래와 같습니다. 

| 작업 | Before | After | 변화 |
|------|--------|-------|------|
| READ | 2초 | 0.6초 | **1.4초 단축** |
| PROCESS | 순차 계산 | 병렬 계산 | 단축 |
| WRITE | 4.5초 | 5.5초 | **1초 증가** |
| **총합** | 7.07초 | 5.08초 | **2초 단축** |

<br>
READ 단축(1.4초) > WRITE 경합 손해(1초)이므로 순이익이 발생했습니다. 여기에 PROCESS 병렬화 이득까지 더해져 총 2초가 단축되었습니다.


---

## 4. 파티션 개수 조절
기존 4개에서 파티션 개수를 조절해가며 결과를 비교해보았습니다.

### 측정 결과

| 파티션 개수 | 처리 시간 | 비고 |
|-------------|-----------|------|
| 3 | 6.94초 | 병렬도 부족 |
| 4 | 5.08초 | **최적** |
| 5 | 5.21초 | 성능 저하 시작 |
| 6 | 6.34초 | 오버헤드 증가 |

### 4개가 최적인 이유 분석

파티션을 늘린다고 무조건 빨라지지 않는다는 것을 알게 되었습니다.

**파티션이 적으면 (3개)**
- 병렬도가 부족하여 리소스를 충분히 활용하지 못함

**파티션이 많으면 (5~6개)**
- 커넥션 풀 경합 증가
- 스레드 컨텍스트 스위칭 오버헤드
- 파티션 관리 비용 증가

---

## 5. 고려한 것들

### 커넥션 풀 계산

```
Worker당 필요 커넥션 = 2개 (Reader + Writer)
총 필요 커넥션 = Worker 수 × 2
```

커넥션 풀 크기는 HikariCP 권장 공식을 따랐습니다.

```
connections = (CPU 코어 × 2) + spindle_count
           = (8 × 2) + 1
           = 17개
```

그래서 최종적으로 아래와 같은 설정이 되었습니다.
- HikariCP: 17개
- 4 Workers × 2 = 8개 사용
- 여유: 9개


---

# 추가 최적화
## 1. ORDER BY 제거

### 배경

파티셔닝 적용 후, READ 쿼리에서 불필요한 ORDER BY를 발견했습니다. 정확히 말하면, 파티셔닝 전까지는 필요했지만 이제는 필요가 없어진 것입니다.

```sql
-- Before: ORDER BY 포함
SELECT p.payment_id, p.pg_transaction_id, ...
FROM payment p
INNER JOIN payment_brand_amount pba ON p.payment_id = pba.payment_id
WHERE p.payment_status = 'APPROVED'
  AND p.settled_at IS NULL
  AND p.payment_id BETWEEN ? AND ?
ORDER BY p.payment_id;
```

### ORDER BY가 필요 없어진 이유

파티셔닝 도입 전에는 단일 스레드가 순차 처리했기 때문에 ORDER BY로 순서를 보장해야 했습니다. 하지만 파티셔닝 후에는 각 Worker가 독립적인 ID 범위를 처리하므로 순서가 의미 없어졌습니다.

```sql
-- After: ORDER BY 제거
SELECT p.payment_id, p.pg_transaction_id, ...
FROM payment p
INNER JOIN payment_brand_amount pba ON p.payment_id = pba.payment_id
WHERE p.payment_status = 'APPROVED'
  AND p.settled_at IS NULL
  AND p.payment_id BETWEEN ? AND ?;
```

### 결과
<img width="598" height="73" alt="image" src="https://github.com/user-attachments/assets/e88746be-0228-4e99-9a1c-345da060b856" />


| 구분 | 처리 시간 |
|------|-----------|
| ORDER BY 포함 | 5.08초 |
| ORDER BY 제거 | 4.77초 |
| 의의 | 0.31초 추가 단축 |

ORDER BY 제거로 filesort 연산이 사라지면서 추가적인 성능 개선이 있었고, 반복 측정에도 5초 이내의 안정적인 결과를 보였습니다.

---

## 7. 결과

| 구분 | 처리 시간 |
|------|-----------|
| Before (단일 스레드) | 7.07초 |
| 파티셔닝 적용 | 5.08초 |
| ORDER BY 제거 | 4.77초 |
| **총 개선** | **2.3초 단축 (33%)** |

---

## 전체 최적화 결과

| 단계 | 처리 시간 | 개선 |
|------|-----------|------|
| 초기 (JPA) | 16.59초 | - |
| SQL 튜닝 | 7.07초 | 9.52초 ↓ (57%) |
| 파티셔닝 | 5.08초 | 1.99초 ↓ (28%) |
| ORDER BY 제거 | 4.77초 | 0.31초 ↓ (6%) |
| **총 개선** | **4.77초** | **71% 감소** |