# gamenuri-k8s

겜누리를 쿠버네티스 클러스터에 올리는 저장소입니다. 클러스터 설치 파일, 서비스 소스, 배포 YAML, 문서가 모두 있어 **clone 한 번으로 작업 환경이 갖춰집니다.** `k8s/`의 앱 배포 YAML은 아직 없습니다.

구축 기록은 [k8s-team3](https://github.com/HahnKa/k8s-team3)(커밋 `1bc1669`에서 가져옴), 서비스의 과거 기록은 [gamenuri-mirror](https://github.com/HahnKa/gamenuri-mirror)(커밋 `3d7cfe7`)에서 찾아봅니다. 두 저장소에서는 작업하지 않습니다.

## 폴더

`k8s/` 아래 번호가 설치 순서입니다. 예외는 [배포 순서](docs/deploy-order.md)에 있습니다. 폴더마다 주 담당이 한 명이고, 세부 작업의 담당자는 지라에 적습니다.

| 폴더 | 내용 | 주 담당 |
|---|---|---|
| [cluster](cluster/) | 클러스터 설치와 회수 | 예찬 |
| [app](app/) | 서비스 소스와 Dockerfile | 시영 |
| [k8s/0-base](k8s/0-base/) | 네임스페이스, 자원 한도, 팀원 권한 | 예찬 |
| [k8s/1-monitoring](k8s/1-monitoring/) | exporter, 경보, 대시보드 | 준영 |
| [k8s/2-data](k8s/2-data/) | DB, Kafka, Elasticsearch | 수호 |
| [k8s/3-pipeline](k8s/3-pipeline/) | kafka-connect, refiner, monstache, 수집 | 시영 |
| [k8s/4-apps](k8s/4-apps/) | frontend, backend, ai-monitor | 시영 |
| [k8s/5-traffic](k8s/5-traffic/) | Gateway, Istio 라우팅 | 예찬 |
| [k8s/6-policy](k8s/6-policy/) | NetworkPolicy, mTLS, 접근 정책 | 예찬 |
| [k8s/7-backup](k8s/7-backup/) | DB 백업, S3, 복원 | 수호 |
| [secrets](secrets/) | 설정과 비밀값의 예시 파일 | 각자 |
| [loadtest](loadtest/) | 부하테스트 | 준영 |
| [docs](docs/) | 설계도, 시방서, 기록 | 함께 (시방서는 준영) |

겜누리 YAML을 넣을 때 폴더마다 `kustomization.yaml`을 두고 `kubectl apply -k k8s/<폴더>`로 설치합니다.
이미지 버전은 `kustomization.yaml`의 `images`에만 적고 `latest`는 쓰지 않습니다.

## 역할분담

| 담당 | 맡은 것 |
|---|---|
| 예찬 | 클러스터·네트워크, Istio, 보안, Git·Harbor |
| 시영 | frontend·백엔드·AI·파이프라인 배포 (코드 개발 아님) |
| 수호 | DB, Kafka, Longhorn, 백업 |
| 준영 | 모니터링, 부하테스트, 시방서 |
| 함께 | 설계도, 통합 테스트, 시연 영상, 발표 |

## Git 규칙

작업 흐름, 태그, 되돌리는 방법은 [Git 전략](docs/git-strategy.md)에 있습니다.

- `main`에 직접 push하지 않고 PR로 합칩니다. 합치기 방식은 Merge commit입니다.
- 브랜치: `<파트>/<지라번호>-<설명>` 예) `data/GNR-12-mariadb`
- 커밋, PR 제목: `[파트] 한 일 (지라번호)` 예) `[data] MariaDB StatefulSet 추가 (GNR-12)`
- 파트: `cluster` `app` `base` `data` `pipeline` `apps` `traffic` `policy` `monitoring` `backup` `loadtest` `docs`
- 모든 PR은 작성자가 아닌 팀원 1명 이상이 승인해야 합칠 수 있습니다. 저장소 소유자가 올린 PR은 예외입니다.
- `kubectl edit`로 고친 것도 바로 YAML에 옮깁니다.

## 올리지 않는 것

비밀번호, API 키, 토큰, 인증서 키, `admin.conf`, DB 덤프(회원 데이터가 있음)는 올리지 않습니다.
