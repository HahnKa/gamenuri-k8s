# secrets

담당(안): 각자 자기 서비스, 규칙은 예찬

값이 빈 예시 파일만 올립니다. 복사해 값을 채운 `.env` 파일은 lb에만 두며 `.gitignore`로 막혀 있습니다.

| 예시 파일 | 넣는 값 | 쿠버네티스에서 |
|---|---|---|
| `gamenuri.env.example` | 주소, 모드, ID처럼 비밀이 아닌 설정 | ConfigMap |
| `keys.env.example` | API 키, 토큰, 비밀번호 | Secret |

```bash
cp secrets/gamenuri.env.example secrets/gamenuri.env
cp secrets/keys.env.example secrets/keys.env
chmod 600 secrets/*.env
```

ConfigMap과 Secret을 만드는 YAML은 아직 없습니다. `k8s/`에 넣을 때 아래 방식으로 만들 수 있습니다. 네임스페이스는 `k8s/0-base`에서 정한 것을 씁니다.

```bash
kubectl -n <네임스페이스> create configmap gamenuri-config --from-env-file=secrets/gamenuri.env
kubectl -n <네임스페이스> create secret generic gamenuri-keys --from-env-file=secrets/keys.env
```

- 주석은 줄을 따로 씁니다. 값 뒤에 붙이면 주석까지 값이 됩니다.
- 빈 값도 환경 변수로 들어가 코드의 기본값을 덮어씁니다. 숫자나 정해진 값만 받는 항목은 비워 두지 않습니다.
- 서비스마다 필요한 값만 넣도록 나누는 것은 YAML을 만들 때 정합니다.
- DB와 캐시 계정은 서비스마다 달라 여기 없습니다. `k8s/2-data`에서 계정별 Secret으로 만듭니다.
