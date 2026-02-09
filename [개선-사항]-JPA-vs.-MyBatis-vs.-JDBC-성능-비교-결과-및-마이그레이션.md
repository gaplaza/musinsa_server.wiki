# 한 줄 요약
프로젝트 초기에는 JPA를 사용하여 빠른 개발을 진행했으나 로그와 모니터링 도구를 통해 Batch INSERT가 전체 처리 시간의 대부분을 차지하고 있음을 확인했습니다. <br> 당시 1순위로 고려하고 있던 JDBC 뿐만 아니라, 집계 쿼리에 사용하고 있던 MyBatis까지 두 가지 기술을 추가 구현하여 비교하였습니다.
비교) jpa.saveAll(), MyBatis Batch INSERT, JDBC Batch INSERT

<br>
<img width="753" height="242" alt="image" src="https://github.com/user-attachments/assets/237c6836-5d5e-40fa-82a2-fe85ee1abf2e" />
<br>50,000건 배치 처리 성능이 6초대에서 1초대로 개선되었습니다. (약 83% 감소) <br>
결과적으로 JDBC의 성능이 가장 우수했기 때문에 모든 배치 처리 로직을 JDBC로 변경하였습니다.

## 1. JDBC 전환 배경

### 1) 초기 상황
프로젝트 초기에는 JPA를 사용하여 빠른 개발을 진행했습니다. 그러나 50,000건의 배치 처리 성능 측정 결과, 목표치인 5초를 크게 초과하는 문제가 발생했습니다.

### 2) 병목이 의심되었던 지점

**ORM 오버헤드**
- JPA의 객체-관계 매핑 비용
- 영속성 컨텍스트 관리 비용
- 자동 변경 감지(Dirty Checking) 비용

순수 JDBC를 사용하면 ORM 레이어의 오버헤드를 제거할 수 있을 것으로 예상했지만, 측정을 통해 실제 개선된 정도를 확인해보고자 하였습니다.

---

## 2. 성능 측정 결과

### 1) 테스트 환경
<img src="https://github.com/user-attachments/assets/0b7a1fb0-2394-4447-bcac-5222daaa3aeb" width="20%">

- 기존 데이터: 10,000,000건 이상
- 대상 데이터: 50,000건

### 2) JPA vs JDBC 비교

#### [초기 구현] JPA
```
총 처리 시간: 약 6초
├─ INSERT: 5.15초
├─ UPDATE: 0.74초
├─ SELECT + GROUP BY: 0.163초
└─ PROCESS: 0.135초
```

**분석**
- INSERT가 전체 시간의 85% 차지
- IDENTITY 전략 사용으로 Batch Insert 불가
- 영속성 컨텍스트 flush 빈번

#### [최종] JDBC
```
총 처리 시간: 약 1초 (83% 감소)
├─ INSERT: 0.981초
├─ UPDATE: 0.651초
├─ SELECT + GROUP BY: 0.162초
└─ PROCESS: 0.112초
```

**적용 사항**
- `rewriteBatchedStatements=true` 설정으로 Batch Insert 활성화
- PreparedStatement 재사용
- 불필요한 추상화 레이어 제거

### 3) MyBatis와의 비교

기존에 집계 쿼리에서 MyBatis를 사용하고 있었기 때문에, JDBC 전환 시 MyBatis와의 성능 차이도 함께 측정해보았습니다.

```
MyBatis 총 처리 시간: 약 3초
JDBC 총 처리 시간: 약 1초
```

MyBatis가 JDBC보다 느린 원인은 XML 파싱 및 결과 매핑 과정에서 발생하는 오버헤드로 추정하고 있습니다. 차이가 크지는 않았으나, 조금이라도 더 빠르고 일관성 있는 배치 처리를 위해 JDBC batch UPDATE 뿐만 아니라 JDBC CursorItemReader를 도입하였습니다.

---

## 3. 마이그레이션을 결정한 근거

|기술|정산 배치에 사용한 이유 또는 사용하지 않은 이유|
|---|---|
|JPA|IDENTITY 전략에서 Batch Insert 불가, 5만 건 엔티티의 Dirty Checking 비용, flush/clear 관리 필요|
|MyBatis|XML 파싱/매핑 오버헤드, JDBC 대비 유의미한 이점 없었음|
|JDBC|여러 정산건을한번에 INSERT 가능, 추상화 레이어 없이 드라이버 직접 호출하여 최소 오버헤드|

1) JDBC가 무조건 빠를 것이라는 가정만으로 마이그레이션을 하고 싶지 않았습니다. 그래서 실제 성능의 확연한 차이를 정량적으로 확인하였습니다.
2) 정산 생성은 복잡한 객체 매핑이 필요하지 않았고, 이 기능에서는 개발 편의성보다 처리 성능이 우선이었습니다.

-> 따라서 배치 처리 로직만 JDBC로 전환하고, 일반 CRUD(Payment, Order 조회 등)는 기존 JPA를 유지하는 하이브리드 방식을 선택했습니다.


---

## 4. 기술 비교

[링크]


---

## 5. 결론

### 성과
- 처리 시간) 6초 → 1초 (83% 감소)
- 목표 달성) 5초 이내 처리 완료
- Baseline 확립) 추가 최적화(인덱스, 파티셔닝)를 위한 기준점 마련
<p align="center">
  <img src="https://github.com/user-attachments/assets/b917edff-b10e-4ad3-9ad5-a13da8b68f06" width="45%">
</p>

### 다음 단계
이 Baseline을 기반으로 DB 레벨 최적화(인덱스 설계, 파티셔닝)를 진행했습니다.