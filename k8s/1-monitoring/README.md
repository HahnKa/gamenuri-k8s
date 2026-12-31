# 1-monitoring

담당(안): 준영

클러스터 설치 직후에 띄워, DB와 앱을 올리는 동안 메모리와 오류를 봅니다. 겜누리용 exporter와 경보는 대상이 뜬 뒤에 적용합니다.

## 클러스터 관제 (k8s-team3에서 가져옴)

Prometheus(NodePort 30003), Grafana(30004), Loki, Alloy, Tempo, Headlamp(30005)입니다. `cluster/cluster-deploy.sh`가 함께 설치합니다.

```bash
./deploy.sh   # 설치
./delete.sh   # 삭제. 저장된 지표와 로그도 없어짐
```

이 부분은 `kubectl apply -k`가 아니라 `deploy.sh`로 설치합니다. 원본의 테스트 앱(`4-app`)은 뺐습니다. `dashboard.json`에 테스트 앱을 보는 패널이 남아 있습니다.

## 겜누리 관제 (`gamenuri/`)

도커 때 쓰던 경보 규칙, Grafana 대시보드, Alertmanager, blackbox, Loki 규칙입니다. **Swarm 이름과 라벨 기준이라 그대로는 동작하지 않습니다.** exporter, 수집 설정, 이상징후 대시보드를 만들 때 바꿔서 씁니다.
