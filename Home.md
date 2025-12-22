## Introduction
대규모 결제 데이터의 실시간 정산을 담당했습니다.<br>
기존 데이터 1억 건 이상의 환경에서 매 분 실행되는 배치가 5초 내에 50,000건을 처리하기까지 병목을 적극적으로 해결하고 개선했던 과정을 공유하겠습니다.
(throughput: 10,000건 이상/s) 

## Result
<p align="center">
  <img src="https://github.com/user-attachments/assets/412597e1-7d77-48f8-92a0-b48e8f054e2d" width="45%">
</p>

## 개선 사항
MVP 구현 이후, 예정된 데이터 트래픽 증가에 대비한 선제적 고도화에 대한 내용입니다. 아래의 개선이 모두 반영된 내용이 Baseline에 해당합니다.
* [1. 아키텍처 변경) RDB 기반 배치](https://github.com/gaplaza/musinsa_server/wiki/RDB-%EA%B8%B0%EB%B0%98-%EB%B0%B0%EC%B9%98-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EB%A1%9C-%EB%B3%80%EA%B2%BD)

* [2. JPA vs. MyBatis vs. JDBC 성능 비교 및 마이그레이션](https://github.com/gaplaza/musinsa_server/wiki/JPA-vs.-MyBatis-vs.-JDBC-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90-%EA%B2%B0%EA%B3%BC%EC%99%80-JPA-to-JDBC-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98)

## 트러블 슈팅

## Deep dive 🤿