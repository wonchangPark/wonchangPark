# 박원창 · 백엔드 개발자

Java와 Spring Boot로 백엔드 서비스를 개발합니다. 새로운 기술을 배우고, 하나의 문제를 풀면서 다음 질문을 찾아가는 걸 좋아합니다.

요즘은 여러 작업이 동시에 실행돼도 데이터가 일관되게 유지되는 조건에 관심이 있습니다. 같은 입력이라도 읽고 쓰는 순서를 바꿔 보면 결과가 달라질 수 있어서, 작은 예제를 직접 만들고 테스트로 확인해 보고 있습니다.

다음으로는 하나의 애플리케이션을 여러 서비스로 나누는 과정을 공부하려고 합니다. 조회 기능부터 분리해 보고, 전환 전후에 같은 결과가 나오는지와 문제가 생겼을 때 기존 방식으로 돌아갈 수 있는지 확인할 계획입니다.

## Labs

- [price-concurrency-lab](https://github.com/wonchangPark/price-concurrency-lab) · SQLite에서 두 작업의 저장 순서를 바꿔 가며 단순 갱신과 버전 조건을 둔 갱신의 결과를 비교했습니다.
- [payment-reliability-lab](https://github.com/wonchangPark/payment-reliability-lab) · 모의 송금에서 응답만 끊어 보고, 곧바로 다시 보낼 때와 원거래를 먼저 조회할 때의 출금 기록을 비교했습니다.
- [review-concurrency-lab](https://github.com/wonchangPark/review-concurrency-lab) · Redis 잠금이 만료되는 상황을 만들고, PostgreSQL 부분 유니크 인덱스가 있을 때 동시 접수 결과가 어떻게 달라지는지 확인했습니다.
- [deployment-precheck-lab](https://github.com/wonchangPark/deployment-precheck-lab) · 배포 전과 도중에 가상 이미지를 삭제해 사전 검사로 막을 수 있는 실패와 막기 어려운 실패를 구분했습니다.

[LinkedIn](https://www.linkedin.com/in/%EC%9B%90%EC%B0%BD-%EB%B0%95-247242256/)
