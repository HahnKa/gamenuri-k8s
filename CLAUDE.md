# gamenuri-k8s 공통 지침

모든 답변은 한국어로 합니다. 겜누리(게임 가격 비교 서비스)를 Docker에서 쿠버네티스로 옮깁니다. 발표·제출일은 2027-01-13입니다.

## 범위
- 1/13까지 **앱 코드 수정과 CI/CD는 하지 않습니다**(CI/CD는 3번째 프로젝트). 배포에 필요한 설정 수정은 됩니다.

## 환경
- control plane 3 + worker 5 + lb 1, Kubespray v2.32.0, 클러스터 DNS 도메인은 `cluster-team3.local`
- Harbor는 클러스터 밖 VM. 자세한 것은 `cluster/vm-setup.md`

## 폴더
- `cluster/` 클러스터, `k8s/` 배포 YAML(번호가 설치 순서, 예외는 `docs/deploy-order.md`), `app/` 소스와 Dockerfile, `secrets/` 예시 파일, `loadtest/`, `docs/`

## Git
- `main`에 직접 push하지 않고 PR로 합칩니다(Merge commit). 작성자가 아닌 팀원 1명의 승인이 필요합니다. 저장소 소유자가 올린 PR은 예외이고, 팀원 PR은 소유자가 확인해 합치면 승인으로 칩니다.
- 다른 파트에 영향이 가는 PR은 올릴 때 **Reviewers**에 승인할 사람을 지정하고, 본문의 "영향 받는 파트"에 적습니다. 누가 승인하는지는 `docs/git-strategy.md`의 "승인받고 합치기" 표를 따릅니다. 그 사람의 GitHub 아이디를 모르면 지어내지 말고 사용자에게 묻습니다.
- 브랜치 `<파트>/GNR-번호-설명`, 커밋·PR 제목 `[파트] 한 일 (GNR-번호)`. 파트는 `README.md` 참고
- Claude도 `claude/...` 같은 자동 이름의 브랜치를 쓰지 않고, 위 형식의 브랜치를 새로 만들어 push합니다. 이 저장소에서는 그렇게 하는 것을 허용합니다.
- PR과 커밋에 Claude 세션 링크를 넣지 않습니다.
- PR 본문에 "Requested by ... · project thread" 줄을 넣지 않습니다.
- PR 본문에 "🤖 Generated with [Claude Code](https://claude.com/claude-code)" 줄을 넣지 않습니다.
- **작업을 시작하기 전에 지라에서 맞는 작업을 찾아 "이 작업(`GNR-번호` 제목)으로 할까요?"라고 묻고 확인을 받습니다.** 사용자에게 번호를 알아 오게 하지 않습니다. 번호를 지어내거나 빼지 않습니다.
- **관련한 작업이 없으면 새 작업을 만들겠다고 제목과 함께 알리고 반드시 지라에 먼저 만들고** 그 번호로 브랜치, 커밋, PR을 씁니다. 지라에 연결되어 있지 않으면 사용자에게 만들어 달라고 하고, 번호를 받을 때까지 커밋하지 않습니다.
- 작업 순서와 지라 상태 변경은 `docs/git-strategy.md`를 따릅니다.

## 하지 말 것
- 비밀번호, API 키, 토큰, `admin.conf`, DB 덤프(회원 데이터 있음)를 커밋하지 않습니다. 공개 저장소입니다.
- 삭제·초기화처럼 되돌릴 수 없는 명령(`cluster-delete.sh`, `kubectl delete`로 PVC·네임스페이스 삭제, DB `DROP`, 토픽 삭제)은 실행 전에 사용자에게 확인합니다.

## 기록
- 결정은 `docs/decisions.md`, 작업은 `docs/work-logs/날짜-이름.md`
