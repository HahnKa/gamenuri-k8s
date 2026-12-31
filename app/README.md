# app

겜누리 서비스 소스와 Dockerfile입니다. [gamenuri-mirror](https://github.com/HahnKa/gamenuri-mirror)의 커밋 `3d7cfe7`에서 과거 기록 없이 가져왔습니다. **1/13까지는 코드를 고치지 않습니다.** 배포에 필요한 설정 수정만 합니다.

폴더 배치는 원본과 같습니다. 빌드는 이 `app/` 폴더에서 합니다.

```bash
cd app
docker build -f deploy/docker/python-service.Dockerfile --build-arg SERVICE=backend -t <harbor>/gamenuri/backend:<버전> .
docker build -f deploy/docker/frontend.Dockerfile -t <harbor>/gamenuri/frontend:<버전> .
```

| 이미지 | Dockerfile (`deploy/docker/`) | 빌드 인자 |
|---|---|---|
| backend, collector, ai-monitor | `python-service.Dockerfile` | `SERVICE=backend`, `collector`, `ai-monitor` |
| refiner | `python-service.Dockerfile` | `SERVICE=pipeline` |
| frontend, kafka-connect, ops-tools, monstache, cadvisor, elasticsearch, kibana | `<이름>.Dockerfile` | 일부는 버전 인자가 필요함. 파일 윗부분 확인 |

`ai-monitor`는 Swarm API를 읽는 부분이 있어 쿠버네티스에서는 일부 기능이 동작하지 않을 수 있습니다. 테스트 코드, 실험 코드, 문서는 가져오지 않았으니 필요하면 원본에서 확인합니다. 옮긴 뒤 이미지 빌드는 아직 해 보지 않았습니다.

각 폴더 안의 README는 원본 그대로라 Docker Swarm/Compose 기준의 설명이 남아 있습니다. 쿠버네티스 설정은 [배포 순서](../docs/deploy-order.md)와 [secrets](../secrets/)를 따릅니다.
