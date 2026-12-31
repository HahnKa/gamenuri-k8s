# gamenuri-k8s

겜누리를 k8s-team3 클러스터에 올리는 YAML과 설계 문서입니다. 지금은 폴더 뼈대만 있습니다.

| 저장소 | 내용 |
|---|---|
| [k8s-team3](https://github.com/HahnKa/k8s-team3) | 클러스터, 관제 도구, Longhorn과 Istio 본체 |
| [gamenuri-mirror](https://github.com/HahnKa/gamenuri-mirror) | 서비스 소스, Dockerfile |
| gamenuri-k8s (이 저장소) | 겜누리 배포 YAML, 부하테스트, 설계도, 시방서 |

겜누리를 지워도 클러스터에 남아야 하는 것은 k8s-team3에 둡니다.

## 폴더

`k8s/` 아래 번호가 설치 순서입니다. 담당은 팀 확정 전입니다.

| 폴더 | 내용 | 담당(안) |
|---|---|---|
| [k8s/0-base](k8s/0-base/) | 네임스페이스, 자원 한도, 팀원 권한 | 예찬 |
| [k8s/1-data](k8s/1-data/) | DB, Kafka, Elasticsearch | 수호 |
| [k8s/2-pipeline](k8s/2-pipeline/) | kafka-connect, refiner, monstache, 수집 | 시영 |
| [k8s/3-apps](k8s/3-apps/) | frontend, backend, ai-monitor | 시영 |
| [k8s/4-traffic](k8s/4-traffic/) | Gateway, Istio 라우팅 | 예찬 |
| [k8s/5-policy](k8s/5-policy/) | NetworkPolicy, mTLS, 접근 정책 | 예찬 |
| [k8s/6-monitoring](k8s/6-monitoring/) | exporter, 경보, 대시보드 | 준영 |
| [k8s/7-backup](k8s/7-backup/) | DB 백업, S3, 복원 | 수호 |
| [secrets](secrets/) | 비밀값 예시 파일 | 각자 |
| [loadtest](loadtest/) | 부하테스트 | 준영 |
| [docs](docs/) | 설계도, 시방서, 기록 | 함께 |

YAML을 넣을 때 폴더마다 `kustomization.yaml`을 두고 `kubectl apply -k k8s/<폴더>`로 설치합니다.
이미지 버전은 `kustomization.yaml`의 `images`에만 적고 `latest`는 쓰지 않습니다.

## Git 규칙

작업 흐름, 태그, 되돌리는 방법은 [Git 전략](docs/git-strategy.md)에 있습니다.

- `main`에 직접 push하지 않고 PR로 합칩니다. 합치기 방식은 Merge commit입니다.
- 브랜치: `<파트>/<지라번호>-<설명>` 예) `data/GNR-12-mariadb`
- 커밋, PR 제목: `[파트] 한 일 (지라번호)` 예) `[data] MariaDB StatefulSet 추가 (GNR-12)`
- 파트: `base` `data` `pipeline` `apps` `traffic` `policy` `monitoring` `backup` `loadtest` `docs`
- 모든 PR은 작성자가 아닌 팀원 1명 이상이 승인해야 합칠 수 있습니다. 저장소 소유자가 올린 PR은 예외입니다.
- `kubectl edit`로 고친 것도 바로 YAML에 옮깁니다.

## 올리지 않는 것

비밀번호, API 키, 토큰, 인증서 키, `admin.conf`, DB 덤프(회원 데이터가 있음)는 올리지 않습니다.
