# 배포 순서

`k8s/` 폴더 번호 순서로 설치합니다. 아직 YAML이 없는 단계는 계획입니다.

| 순서 | 할 일 | 위치 |
|---|---|---|
| 1 | 클러스터 설치. 클러스터 관제 도구도 함께 설치됨 | `cluster/cluster-deploy.sh` |
| 2 | 네임스페이스, 자원 한도, 권한 | `k8s/0-base` |
| 3 | 관제 확인 | `k8s/1-monitoring` |
| 4 | 데이터를 올리기 전에 필요한 것: Longhorn, Harbor에 이미지 올리기 | `cluster/`, `app/` |
| 5 | DB, Kafka, Elasticsearch 설치와 초기화, 덤프 복원 | `k8s/2-data` |
| 6 | refiner, monstache(Elasticsearch 채우기), 커넥터 등록 | `k8s/3-pipeline` |
| 7 | frontend, backend, ai-monitor | `k8s/4-apps` |
| 8 | Istio 설치, Gateway와 라우팅 | `cluster/`, `k8s/5-traffic` |
| 9 | NetworkPolicy, mTLS. 하나씩 켜며 확인 | `k8s/6-policy` |
| 10 | DB 백업 | `k8s/7-backup` |
| 11 | 수집 CronJob 켜기 | `k8s/3-pipeline` |

겜누리용 exporter와 경보(`k8s/1-monitoring`)는 대상이 뜬 뒤에 적용합니다. 먼저 적용해도 "대상 없음"으로 보일 뿐입니다.

## 번호와 다른 것

- **수집 CronJob은 맨 마지막에 켭니다.** `3-pipeline`에 있지만 덤프 복원이 끝나기 전에 돌면 데이터가 섞일 수 있습니다. `suspend: true`로 만들어 둡니다.
- **백업은 데이터 복원 직후(5번 뒤)에 먼저 켜도 됩니다.** 작업 중 실수에 대비할 수 있습니다.
- **Istio 사이드카를 앱이 뜬 뒤에 켜면 앱 파드를 한 번 재시작해야 합니다.** 예) `kubectl -n <네임스페이스> rollout restart deployment`

## 복원할 때

덤프는 도커 프로젝트 압축 파일(`4팀_겜누리.zip`) 안의 `4.데이터/2026-12-17.zip`입니다(2026-12-17 17:23 KST 시점). **회원 데이터가 들어 있으니 Git에 올리지 않습니다.**

| 파일 | 넣는 곳 |
|---|---|
| `mariadb.sql.gz` (약 20MB) | MariaDB `gamenuri` |
| `mongo.archive.gz` (약 216MB) | MongoDB `gamenuri_raw` (`mongorestore --drop`) |
| `refiner-state/` 2개 | refiner의 `/state` |
| `SHA256SUMS` | 넣기 전에 `sha256sum -c`로 확인 |

압축과 체크섬은 확인했고 DB에 실제로 복원해 보지는 않았습니다. [도커 때 복원 스크립트](../k8s/7-backup/restore-reference/restore.sh)는 `docker exec` 방식이라 `kubectl exec -i`로 바꿔야 합니다. API 키가 없으면 수집 CronJob을 켜지 않고 덤프 데이터만 씁니다.

1. MongoDB 복제 세트 구성, DB 계정과 테이블, Elasticsearch 인덱스, Kafka 토픽을 먼저 만듭니다.
2. monstache를 끈 채 MariaDB와 MongoDB에 덤프를 넣습니다.
3. refiner 상태 파일을 refiner의 PVC에 넣고 refiner를 시작합니다.
4. monstache를 켜 Elasticsearch를 채우고 커넥터를 등록합니다.
