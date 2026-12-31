# 1-data

담당(안): 수호

mariadb, mongodb, kafka, valkey, elasticsearch를 폴더로 나눠 둡니다. Service 이름은 Swarm 때와 같게 합니다(`mariadb-pr`, `mongodb-pr`, `kafka1`, `elk` 등).

## 가져온 초기화 파일

| 폴더 | 내용 |
|---|---|
| `mariadb/erd.sql` | 테이블 정의와 기본 데이터. 테이블을 바꿀 때는 이 파일을 고칩니다 |
| `mongodb/init-collections.js` | 컬렉션과 인덱스 |
| `kafka/create-topics.sh` | 토픽 생성 |
| `elasticsearch/` | 인덱스, 템플릿, 파이프라인 정의 |
| `init-reference/` | 도커 때의 계정 생성과 초기화 순서(`docker exec` 방식). 참고해서 Job으로 다시 씁니다 |
