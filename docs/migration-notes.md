# 옮길 때 주의할 것

Docker(Swarm/Compose)에서 쿠버네티스로 옮기며 코드가 아니라 설정에서 바꿔야 하는 것과 미리 알아 둘 것입니다. 저장소의 스택 파일과 코드를 보고 정리한 것이며 **클러스터에서 확인하지는 않았습니다.**

## 배포 YAML

1. **Service 이름을 Swarm 서비스 이름과 같게** 합니다(`mariadb-pr`, `mongodb-pr`, `kafka1`, `elk` 등). 설정과 커넥터를 그대로 쓸 수 있습니다.
2. **`enableServiceLinks: false`** 를 넣습니다. `kafka-connect` 같은 Service가 `KAFKA_...` 환경 변수를 만들어 Kafka 설정과 섞일 수 있습니다.
3. **Secret:** `app/deploy/docker/secrets-env.sh`는 `/run/secrets`의 대문자 이름 파일을 환경 변수로 읽습니다. Secret 볼륨을 `/run/secrets`에 붙이는 파드에는 `automountServiceAccountToken: false`를 넣습니다(토큰 마운트 경로와 겹침).
4. **파일 권한:** 스택 파일에서 Elasticsearch 비밀번호 파일(uid 1000)과 MongoDB keyfile(uid 999)은 0400입니다. 같게 맞춥니다.
5. **nginx:** `resolver 127.0.0.11`은 Docker 전용입니다. [검토해야 할 것](review-todo.md#설계할-때)처럼 Service 전체 이름을 쓰거나, `resolver` 줄을 지우고 서비스마다 `upstream`을 만듭니다.

## 노드

- Elasticsearch가 뜨는 워커에 `vm.max_map_count=262144`를 넣습니다.
- MongoDB 8.0은 CPU의 AVX가 필요합니다. 워커에서 `grep -c avx /proc/cpuinfo`가 0이 아닌지 먼저 확인합니다.
- Harbor 인증서를 모든 노드에 넣습니다([VM 구성 7절](../cluster/vm-setup.md#7-harbor-인증서-harbor-이미지를-쓸-경우)).

## 볼륨과 Longhorn

- [설치 요건](https://longhorn.io/docs/1.13.1/deploy/install/): Kubernetes 1.34 이상, 모든 워커에 `open-iscsi`(iscsid 실행), `iscsi_tcp` 모듈, `nfs-common`. Ubuntu의 `multipathd`는 볼륨 마운트를 방해할 수 있어 preflight 경고를 확인합니다.
- DB와 Kafka는 스스로 복제하므로 [복제본 1개 + `strict-local`](https://longhorn.io/docs/latest/best-practices/)이 권장됩니다. 전부 2개로 하면 디스크가 모자랄 수 있습니다.
- `strict-local`이나 `local-path` 볼륨은 노드가 꺼지면 파드를 다른 노드로 못 옮깁니다. DB 자체 복제(Replica, rs0, 브로커 3대)로 버팁니다.
- Longhorn 권장 최소는 노드당 4 vCPU인데 지금 워커는 2 vCPU입니다.

## Istio

- [Istio 1.32는 Kubernetes 1.33~1.37을 지원](https://istio.io/latest/docs/releases/supported-releases/)합니다.
- 기본 요청값이 큽니다(1.32.2 차트 기준 istiod 500m/2GB, 사이드카 100m/128MB). istiod 요청값을 낮춰 설치합니다.
- 사이드카는 frontend와 백엔드 5개에만 넣습니다. 전부 넣으면 CPU가 먼저 모자랄 수 있습니다.
- Pod Security를 restricted로 걸면 사이드카 초기화 컨테이너가 막힐 수 있어 `istio-cni`가 필요합니다.
- NetworkPolicy로 막을 때는 DNS와, 메시에 넣은 파드의 istiod 접속을 열어야 합니다.
- 입구는 Istio의 Gateway API 구현을 쓰면 컨트롤러를 따로 깔지 않아도 됩니다(Gateway API CRD 필요). ingress-nginx는 [2026년 3월에 지원이 끝났습니다](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/).

## 구축 때 겪은 문제

| 문제 | 해결 |
|---|---|
| 새로 쓰려는 IP가 다른 VM의 고정 IP와 겹침 | 받은 IP는 먼저 비었는지 `arp -a`로 확인 |
| 라이브 스냅샷이 끝나지 않고 VM이 다시 켜짐 | VM을 끄고 스냅샷. 스냅샷과 배포는 한 사람만 |
| PC1이 꺼지면 master 2대가 같이 꺼짐 | 장애 시험은 VM 한 대씩 |
