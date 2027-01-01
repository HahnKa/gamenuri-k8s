# cluster

쿠버네티스 클러스터를 만들고 지웁니다. control plane 3 + worker 5 + lb 1 (VM 9대), Kubespray v2.32.0.

| 파일 | 내용 |
|---|---|
| [vm-setup.md](vm-setup.md) | IP 배치, VM 사양, lb와 Harbor 인증서 설정 |
| `cluster-deploy.sh` | 준비, Kubespray 설치, 관제 도구와 Headlamp 설치 |
| `cluster-delete.sh` | 관제 도구 회수, 클러스터 삭제. **저장된 데이터도 지워짐** |
| `kubespray/` | 인벤토리, 설정 값, HAProxy 설정, 준비 스크립트 |

## 처음 준비 (lb에서 한 번)

lb의 SSH 키를 노드 8대에 등록(`ssh-copy-id`)하고, HAProxy를 설치해 `kubespray/haproxy.cfg`를 `/etc/haproxy/haproxy.cfg`로 복사한 뒤 실행합니다.

```bash
sudo apt -y install git python3-venv
cd ~
git clone https://github.com/HahnKa/gamenuri-k8s.git
git clone --depth 1 --branch v2.32.0 https://github.com/kubernetes-sigs/kubespray.git
python3 -m venv ~/kubespray-venv
source ~/kubespray-venv/bin/activate
cd ~/kubespray
pip install -r requirements.txt
cp -r inventory/sample inventory/team3-5w
cp -r ~/gamenuri-k8s/cluster/kubespray/team3-5w/. inventory/team3-5w/
```

## 배포와 회수

lb의 tmux 안에서 실행합니다.

```bash
~/gamenuri-k8s/cluster/cluster-deploy.sh          # 배포
~/gamenuri-k8s/cluster/cluster-deploy.sh --again  # 중간에 실패했을 때 이어서
~/gamenuri-k8s/cluster/cluster-delete.sh          # 회수
```

- 이 저장소로 옮긴 스크립트는 **아직 실제 클러스터에서 실행해 보지 않았습니다.** 첫 배포 전에 스냅샷을 찍습니다.
- Secret은 etcd에 암호화해 저장합니다. 키는 처음 설치할 때 lb의 `~/kubespray/inventory/team3-5w/credentials/kube_encrypt_token.creds`에 생깁니다. **etcd 스냅샷을 복원할 때 필요하므로** 따로 보관하고, Git이나 스냅샷과 같은 곳(S3 버킷)에는 올리지 않습니다.
- 이미 떠 있는 클러스터에 암호화를 켜면 그전에 만든 Secret은 다시 저장해야 암호화됩니다(`kubectl get secrets -A -o json | kubectl replace -f -`). 새로 설치하면 필요 없습니다.
- MetalLB IP는 지금 `192.168.0.230` 1개입니다(`kubespray/team3-5w/group_vars/k8s_cluster/zz-team3.yml`). 바꿀 때는 이 파일의 `ip_range`를 고치고, 떠 있는 클러스터는 `kubectl -n metallb-system edit ipaddresspool primary`로 고칩니다. 문서와 설정에 적힌 `.230`도 함께 바꿉니다.
- 구축 때의 워크북, 그림, 문제 해결 기록은 [k8s-team3](https://github.com/HahnKa/k8s-team3)에 있습니다.
