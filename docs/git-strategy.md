# Git 전략

`main` 하나와 짧은 작업 브랜치를 쓰는 **GitHub Flow**에, 시점마다 태그를 붙입니다. `main`에 있는 것이 클러스터에 떠 있는 것과 같게 유지하는 것이 목표입니다.

## 왜 이 방식인가

| 방식 | 우리에게 맞는지 |
|---|---|
| **GitHub Flow + 태그 (선택)** | 클러스터가 하나이고 1/13까지 짧게 작업하므로, 합치는 단계가 하나인 것이 맞음 |
| Git Flow (`develop`, `release`, `hotfix`) | 여러 버전을 함께 운영할 때 쓰는 방식. 같은 변경을 두 번 합쳐야 하고, `develop`을 띄울 클러스터가 따로 없음 |
| 환경별 브랜치 (`dev`, `prod`) | 환경이 하나라 나눌 것이 없음. 환경이 늘어도 브랜치 대신 Kustomize overlay 폴더로 나눔 |
| `main`에 바로 push | 가장 빠르지만 누가 무엇을 바꿨는지 확인하고 되돌리기 어려움 |

나중에 Argo CD를 붙이면 `main`을 보고 클러스터에 맞추게 하면 됩니다. 브랜치 방식은 바꾸지 않습니다.

## 작업 흐름

1. 지라 작업을 "진행 중"으로 바꿉니다.
2. 최신 `main`에서 브랜치를 만듭니다. 작업 하나에 브랜치 하나, 길어도 하루 이틀 안에 합칩니다.
3. `kubectl diff -k k8s/<폴더>`로 바뀌는 것을 봅니다.
4. 자기 폴더만 클러스터에 적용해 확인합니다.
5. PR을 올리고 확인한 결과를 적은 뒤, 팀원 1명에게 승인을 받아 그날 안에 합칩니다.
6. 브랜치를 지우고 지라 작업을 "완료"로 바꿉니다.

확인하다 그만두면 `main`의 내용을 다시 적용해 클러스터를 되돌립니다.

```bash
git switch main && git pull
git switch -c data/GNR-12-mariadb
# YAML 작성
kubectl diff -k k8s/1-data
kubectl apply -k k8s/1-data
git add k8s/1-data && git commit -m "[data] MariaDB StatefulSet 추가 (GNR-12)"
git push -u origin data/GNR-12-mariadb
```

브랜치, 커밋, 파트 이름은 [README](../README.md#git-규칙)를 따릅니다.

## 승인받고 합치기

모든 PR은 **작성자가 아닌 팀원 1명 이상이 승인해야** 합칠 수 있습니다. GitHub의 `main` 보호 규칙이 승인 없는 합치기를 막습니다.

저장소 소유자(HahnKa)는 예외로, 승인 없이 PR을 합칠 수 있습니다. 소유자도 `main`에 바로 push하지 않고 PR을 거칩니다. 이 예외는 소유자가 올린 PR에만 쓰고, 팀원 PR은 승인을 받은 뒤 합칩니다.

| 바꾼 것 | 승인할 사람 |
|---|---|
| 자기 폴더, 문서 | 팀원 아무나 1명 |
| 다른 사람 폴더 | 그 폴더 담당 |
| `k8s/0-base`, `k8s/5-policy` | 영향을 받는 파트의 담당 |
| DB 볼륨, StatefulSet의 저장소 설정, 삭제 작업 | 수호. 수호가 올린 PR은 예찬. 백업이 있는지 먼저 봄 |

GitHub이 막는 것은 "승인 1명"까지입니다. 누가 승인하는지는 팀 약속입니다.

- 올린 사람은 PR의 **Reviewers**에 승인할 사람을 지정하고 메신저로 알립니다.
- 승인하는 사람은 **Files changed → Review changes → Approve**를 누릅니다. 고칠 것이 있으면 **Request changes**를 고릅니다.
- 볼 것: 비밀값이 없는지, 다른 파트에 영향이 없는지, 클러스터에서 확인한 결과가 적혀 있는지.
- 승인 뒤에 새 커밋을 올리면 승인이 취소되어 다시 받아야 합니다.
- 승인받은 뒤 합치는 것은 올린 사람이 합니다.
- 되돌리는 PR도 승인이 필요합니다. 급하면 소유자에게 부탁합니다.

## 태그

되돌아갈 수 있는 시점을 남깁니다. 태그는 `main`에만 붙이고, 붙이기 전에 클러스터가 `main`과 같은지 확인합니다. 날짜는 작업 일정(안) 기준입니다.

| 태그 | 시점 | 목표일 |
|---|---|---|
| `v0.1-screen` | 겜누리 화면이 나옴 | 1/6 |
| `v0.2-required` | Istio, 보안, 백업, 대시보드까지 필수 요구사항이 동작 | 1/8 |
| `v0.9-freeze` | 부하테스트 조정 끝. 이후에는 오류 수정만 합침 | 1/12 |
| `v1.0-submit` | 제출본 | 1/13 |

```bash
git switch main && git pull
git tag -a v0.1-screen -m "겜누리 화면 확인" && git push origin v0.1-screen
```

## 문제가 생겼을 때 되돌리기

1. GitHub의 합쳐진 PR에서 **Revert**를 눌러 되돌리는 PR을 만들고, 승인받아 합칩니다.
2. `git pull` 한 뒤 그 폴더를 다시 `kubectl apply -k` 합니다.

- 되돌린 PR이 새로 만든 오브젝트는 `apply`로 지워지지 않습니다. `kubectl delete`로 따로 지웁니다.
- DB 데이터는 Git으로 돌아가지 않습니다. 백업에서 복원합니다.
- 급해서 `kubectl`로 먼저 고쳤으면 그날 안에 YAML과 PR로 남깁니다.

## 저장소가 두 개 이상 바뀔 때

클러스터 쪽을 먼저 합치고 적용합니다. 예를 들어 Longhorn은 `k8s-team3`에서 먼저 설치하고, 그 StorageClass를 쓰는 DB YAML을 여기에 합칩니다. PR 본문에는 짝이 되는 PR 링크를 적습니다.

이미지는 `gamenuri-mirror`에서 빌드해 Harbor에 올린 뒤, 여기서 이미지 버전을 바꾸는 PR을 올립니다.
