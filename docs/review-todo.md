# 검토해야 할 것

2026-12-31 저장소를 검토하며 찾은 것입니다. 당시에는 역할을 나누기 전이라 고치지 않고 적어 두었습니다. [담당](../README.md#역할분담)이 지라 작업으로 옮기고, 끝난 줄은 체크합니다.

## 관제, 클러스터

- [ ] 관제 설치 스크립트(`k8s/1-monitoring/deploy.sh`)가 중간 오류를 무시하고 넘어갑니다. 실패해도 성공처럼 끝날 수 있습니다.
- [ ] 관제 도구의 로그인 설정과 공개 범위를 점검합니다. 비밀번호는 Secret으로 넣습니다.
- [ ] Headlamp를 평소에 어떤 권한으로, 어떤 경로로 쓸지 정합니다.
- [ ] Headlamp 플러그인이 쓰는 이미지와 도구 버전이 고정되어 있지 않습니다. 이미지 보안 요구사항과 함께 봅니다.

## 설계할 때

- [ ] Longhorn을 쓰려면 노드에 `open-iscsi`가 필요합니다. VM 설정 문서와 준비 스크립트에 아직 없습니다.
- [ ] `k8s/4-apps/frontend/default.conf`는 DNS 주소만 바꾸면 502가 날 수 있습니다. nginx의 `resolver`는 짧은 이름을 찾지 못하므로 Service의 전체 이름(`<서비스>.<네임스페이스>.svc.cluster-team3.local`)을 씁니다.
- [ ] 메모리 배분을 정합니다. 도커 때 예약 합계가 약 14GB(워커 5대 합계 30GB)이고, Istio 사이드카와 관제가 더 올라갑니다.
- [ ] ai-monitor의 `AI_ENVIRONMENT`, `AI_SERVICES` 기본값이 Swarm 기준입니다. 설정으로 바꿔 넣습니다.

## 계정, 권한, 설치 정리 (GNR-64)

2026-12-31에 추가했습니다. 기록만 하고 바꾸지 않았습니다. headlamp와 kubectl-ai는 팀이 꼭 쓰는 도구입니다.

- [ ] 리눅스 계정, 클러스터 접속 설정(kubeconfig), Headlamp 토큰, RBAC가 제대로 설정되어 있지 않을 수 있습니다. 누가 어떤 권한으로 접속하는지 점검합니다. 관련 작업: GNR-41, GNR-19
- [ ] kubectl-ai를 읽기 전용 계정으로 실행할지 정합니다. 지금은 관리자 권한을 씁니다.
- [ ] kubectl-ai 설치 순서는 [k8s-team3의 워크북](https://github.com/HahnKa/k8s-team3/blob/main/docs/workbooks/4-kubectl-ai.md)에만 있습니다. 이 저장소로 옮길지 정합니다.
- [ ] 기존에 설치한 것을 지우고 새로 설치할지는 인프라 개선안을 정한 뒤 결정합니다. 지우면 저장된 지표와 로그가 없어집니다.
- [ ] 관제 도구는 바뀔 수 있습니다. 전용 대시보드를 따로 설계하고 있습니다.

## cAdvisor와 ai-monitor (GNR-64)

2027-01-01에 추가했습니다. 기록만 하고 코드와 Dockerfile은 지우거나 바꾸지 않았습니다.

- [ ] cAdvisor는 kubelet에 들어 있는 것(`/metrics/cadvisor`)을 씁니다. 지금 Prometheus 설정에 `cadvisor` 수집이 있어 별도 이미지는 필요 없습니다.
- [ ] 도커 때의 대시보드와 경보 규칙(`k8s/1-monitoring/gamenuri/`)은 도커 라벨과 `job="cadvisor"` 기준입니다. 파드, 네임스페이스 라벨로 바꿔야 합니다.
- [ ] 지금 `cadvisor` 수집은 CPU, 메모리 사용량, 네트워크 지표만 남깁니다. 옛 규칙이 쓰는 `container_last_seen`, `container_oom_events_total`, `container_spec_memory_limit_bytes`는 버려지므로, 필요하면 남길 목록을 늘리거나 kube-state-metrics 지표로 바꿉니다.
- [ ] ai-monitor는 그대로 쓰지 않고 준영이 새로 만들 가능성이 큽니다(확정 아님). 확정되면 위의 ai-monitor 설정 항목은 필요 없어집니다.

## 아직 확인하지 않은 것

- [ ] 옮긴 배포, 회수 스크립트를 실제 환경에서 실행
- [ ] 이미지 빌드
- [ ] 팀원 초대와 승인 권한
