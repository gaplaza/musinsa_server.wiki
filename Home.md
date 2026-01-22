## Introduction
대규모 결제 데이터의 실시간 정산을 담당했습니다.<br>
기존 데이터 1억 건 이상의 환경에서 매 분 실행되는 배치가 5초 내에 50,000건을 처리하기까지 병목을 적극적으로 해결하고 개선했던 과정을 공유하겠습니다.
(throughput: 10,000건 이상/s) 

## Result
#### 변경 요소 및 효과
<p align="center">
  <img src="https://github.com/user-attachments/assets/412597e1-7d77-48f8-92a0-b48e8f054e2d" width="45%">
</p>

#### 단위 테스트 커버리지
<p align="center">
<img src="https://github.com/user-attachments/assets/3663c02d-ee3d-4419-ad8c-b47028f6f9ff" width="60%">
</p>

#### 부하 테스트 환경과 시나리오
<p align="center">
<img src="https://github.com/user-attachments/assets/346cfd75-5a90-496d-a533-0f5bcf4804ec" width="45%">
</p>

## 개선 사항
대규모 트래픽 환경을 대비한 아키텍처 및 성능 개선 작업입니다.<br>다음 개선을 거쳐 성능 측정의 기준이 되는 Baseline을 구성했습니다.
* [1. 아키텍처 변경) RDB 기반 배치](https://github.com/gaplaza/musinsa_server/wiki/%5B%EA%B0%9C%EC%84%A0-%EC%82%AC%ED%95%AD%5D-RDB-%EA%B8%B0%EB%B0%98-%EB%B0%B0%EC%B9%98-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EB%A1%9C-%EB%B3%80%EA%B2%BD)

* [2. JPA vs. MyBatis vs. JDBC 성능 비교 및 마이그레이션](https://github.com/gaplaza/musinsa_server/wiki/%5B%EA%B0%9C%EC%84%A0-%EC%82%AC%ED%95%AD%5D-JPA-vs.-MyBatis-vs.-JDBC-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90-%EA%B2%B0%EA%B3%BC-%EB%B0%8F-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98)

## 성능 최적화
Baseline 대비 처리 시간을 목표치인 5초 이내로 개선한 과정입니다.
* [1. SQL 튜닝](https://github.com/gaplaza/musinsa_server/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-SQL-%ED%8A%9C%EB%8B%9D)

* [2. 청크 사이즈 조절](https://github.com/gaplaza/musinsa_server/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-%EC%B2%AD%ED%81%AC-%EC%82%AC%EC%9D%B4%EC%A6%88-%EC%A1%B0%EC%A0%88)

* [3. Spring Batch 파티셔닝](https://github.com/gaplaza/musinsa_server/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-Spring-Batch-%ED%8C%8C%ED%8B%B0%EC%85%94%EB%8B%9D)

## Deep dive 🤿