# 2-pipeline

담당(안): 시영

kafka-connect, 커넥터 등록 Job, refiner, monstache, es-users-sync, 수집 CronJob을 둡니다. 수집 CronJob은 `suspend: true`로 시작하고, 덤프 복원이 끝난 뒤 켭니다.
