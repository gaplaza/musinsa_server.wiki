# 정산 아키텍처 변경 (Event-Driven -> Batch 기반)

> Kafka 기반 이벤트 드리븐 아키텍처에서 RDB 폴링 기반 배치 아키텍처로 전환하여 <br> 인프라 비용을 절감하면서 **10,000 TPS, 5초 이내 집계**의 준실시간 처리 목표를 달성했습니다.

---

## 1. 배경

### 1) 성능 요구사항

| 항목 | 목표 |
|------|------|
| 처리량 | 분당 배치가 돌 때마다 5초 이내로 5만 건 (10,000 TPS) |
| 지연 | 최대 5초 (준실시간) |
| 대상 데이터 | 1억 건 이상의 결제 레코드 |

### 2) 초기 설계: Event-Driven Architecture

프로젝트 초기에는 MSA 환경을 고려하여 Kafka + Outbox Pattern 기반의 이벤트 드리븐 아키텍처를 설계했습니다.

<img width="713" height="131" alt="image" src="https://github.com/user-attachments/assets/61d48c5f-0204-4bcd-99e8-baafa067d673" />

설계 의도는 아래와 같았습니다.
- Payment와 Settlement 도메인의 완전한 분리 및 장애 격리
- Consumer 추가를 통한 손쉬운 기능 확장 (알림, 쿠폰, 포인트 등)
- Outbox Pattern으로 메시지 유실 방지

---

## 2. 변경한 이유

설계 변경 이유 성능 목표 달성을 위해 설계를 마쳤으나, 구현 전 비용 효율성과 기술적 타당성을 재검토했습니다. 
특히 한정된 예산 내에서 Kafka 도입이 최선의 선택인지 확인하기 위해 다음 요소를 고려했습니다.

- 비용 측면) 인프라 예산(50만 원) 내에서 운영 안정성을 확보해야 했습니다.
- 확장성 측면) 즉각적인 메시지 큐 도입의 실익이 낮았습니다.
  - 초기에 비해 각 도메인의 구현 계획에 지속적인 변경이 있었습니다. 따라서 팀 내에서 Consumer 추가 계획이 불확실했습니다. 
- 성능 측면) RDB 최적화만으로 목표치(10,000 TPS)에 도달할 수 있는지 확인이 필요했습니다.

따라서 RDB의 한계를 먼저 시험해보기로 결정했습니다. 
그리고 검증 결과, Batch 최적화와 인덱싱, 파티셔닝만으로도 단일 노드에서 목표 성능을 충분히 달성할 수 있음을 확인했습니다.



## 3. 현재 아키텍처

### 전체 흐름
<img width="699" height="124" alt="image" src="https://github.com/user-attachments/assets/5e509465-ff08-4d83-bda9-b8dbc79a6f8f" />

### 핵심 설계 요소

#### 1. `settled_at` 컬럼을 활용한 상태 관리

Outbox 테이블 대신 Payment 테이블의 `settled_at` 컬럼을 만들어 정산 처리 여부를 판단하였습니다.

| 상태 | 의미 |
|------|------|
| settled_at가 NULL이면 | 미정산 (배치 대상) |
| settled_at가 NULL이 아니면 | 정산 완료 |

이때, Settlement INSERT와 `settled_at` UPDATE가 동일 트랜잭션에서 처리되어 중복 생성이 원천 차단됩니다.

#### 2. 브랜드별 금액 사전 계산으로 JOIN 최적화

정산 시 필요한 브랜드별 금액 계산에는 5개 테이블 JOIN이 필요했습니다. 이를 결제 승인 시점에 미리 계산하여 별도 테이블에 저장함으로써 배치 처리 속도를 **10배** 개선했습니다.

```
[기존] 배치 시점 5-table JOIN (매 건마다 실행)
       Payment → Order → OrderProduct → ProductOption → Product

[개선] 결제 승인 시 1회 계산 후 저장
       → 단일 테이블 조회로 변경
```

#### 3. 스케줄러 구성

| 스케줄러 | 주기 | 역할 |
|---------|------|------|
| Settlement Creation | 매분 | 건별 정산 데이터 생성 (50,000건/분) |
| Aggregation | 10초 | 실시간 집계 (Daily/Weekly/Monthly/Yearly) |
| Daily Batch | 매일 01:00 | Daily 최종 정합성 검증 |
| Completion | 매일 09:00 | 정산 완료 처리 |

