# 7-backup

담당(안): 수호

DB 덤프 CronJob, S3 업로드, 복원 Job을 둡니다. 복원 Job은 자동으로 실행하지 않습니다. etcd 백업은 `cluster/`에 둡니다.

`restore-reference/restore.sh`는 도커 때 복원 스크립트(`docker exec` 방식)입니다. 덤프 파일은 Git에 올리지 않습니다. 백업 스크립트는 `app/deploy/docker/backup.sh`에 있습니다.
