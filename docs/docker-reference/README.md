# 도커 프로젝트 참고 자료

**이전 환경(Docker Swarm/Compose)의 값이라 참고용입니다.** 쿠버네티스 설정의 기준이 아닙니다.

| 파일 | 주요 내용 |
|---|---|
| `겜누리_기능명세서.xlsx` | 화면별 기능(홈, 검색, 상세, 로그인, 마이페이지, 챗봇)과 데이터 파이프라인, 수집 주기 |
| `겜누리_API명세서.xlsx` | 서비스별 API 경로, 파라미터, 로그인 필요 여부 |
| `겜누리_Kafka명세서.xlsx` | 브로커 3 + 컨트롤러 2, 토픽(파티션 3, 복제본 3, min.insync 2), 커넥터 25개, 서버 배치(옛 내부 IP) |
| `겜누리_데이터명세서.xlsx` | MariaDB 테이블 29개의 컬럼 |
| `겜누리_시방서.xlsx` | 서비스별 자원 예약과 상한, 부하 시험 결과, 합격 기준, 남은 과제 |
| `docker-stack.yml`, `docker-stack.local-lite.yml` | 서비스 구성의 원본과 작은 버전 |

## 구성 요약 (`docker-stack.yml`)

서비스 52개 = 계속 도는 것 41개 + 정해진 때만 도는 작업 11개(수집 8, `connect-apply`, `backend-alerts`, `backup`). secret 28개, config 11개, 네트워크 5개(`front`, `back`, `kafka`, `db`, `mon`), 볼륨 22개입니다.

| 묶음 | 서비스 |
|---|---|
| 프론트 | `frontend` (nginx + React, API 게이트웨이 겸용) |
| 백엔드 (이미지 1개) | `user-svc`, `game-svc`, `price-svc`, `review-svc`, `event-svc` (`SERVICE_DOMAINS`로 구분) |
| DB | `mariadb-pr`, `mariadb-re`, `mongodb-pr`, `mongo-se1`, `mongo-se2`, `valkey`, `elasticsearch` |
| 파이프라인 | `kafka1`~`5`, `kafka-connect`, `refiner`, `monstache`, `es-users-sync` |
| 운영 | `prometheus`, `alertmanager`, `loki`, `alloy`, `ai-monitor`, `kibana`, `portainer`, exporter들, `swarm-cronjob` 등 |

`portainer`와 `swarm-cronjob`은 옮기지 않습니다(Headlamp, CronJob으로 대체).

## 옮길 때 참고할 값 (시방서)

- 메모리 예약/상한: frontend 64M/128M, API 5개 각 160M/512M, MariaDB 640M/1G, MongoDB 640M/1G, Elasticsearch 2560M/3G
- 목표 동시 사용자 50명: 실패 0%, 가격 API p95 1.1초(조건부)
- 100명 이상: price-svc가 응답하지 못해 504. 헬스체크가 DB를 함께 봐서 컨테이너가 교체됨 → probe를 만들 때 주의

명세서마다 숫자가 다른 곳이 있습니다(예: Kafka 버전 3.8.0과 스택의 4.4.0). 다를 때는 `docker-stack.yml`과 `app/` 코드를 따릅니다.
