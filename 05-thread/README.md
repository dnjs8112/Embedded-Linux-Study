# POSIX Thread와 동기화

같은 프로세스의 스레드는 주소 공간과 파일 디스크립터 등을 공유하지만 각 실행 흐름과 스택은 별도이다.

pthread_create(&tid, NULL, worker, NULL): 새 스레드가 worker 함수에서 실행된다. pthread_join(tid, NULL): 해당 스레드가 종료될 때까지 기다리고 회수한다. 강제 종료 함수가 아니다. pthread 함수들은 일반적으로 오류 번호를 직접 반환한다.

## Mutex vs Semaphore

| 도구 | 역할 |
|---|---|
| mutex | 공유 자원 임계구역의 상호 배제 |
| semaphore | 사용 가능한 자원 또는 이벤트 수 관리 |
| atomic | 특정 연산을 분리 불가능하게 수행 |

빵 생산 실습의 개념: 생산자는 빵을 생성하고 sem_post, 포장자는 sem_wait으로 빵을 확보한다. 10개 단위 포장이나 여러 스레드의 box_count 갱신은 별도의 공유 상태 보호가 필요하다. POSIX sem_wait은 자원이 0일 때 대기하며, 구현 내부의 음수 카운터 모델과 공개 API 동작을 혼동하지 않는다.

## Reentrant / MT-Safety

재진입 가능성은 실행 도중 다시 호출되어도 안전한 성질이다. MT-Safe는 여러 스레드에서 동시에 사용해도 안전한 성질이다. 잠금을 사용해 MT-Safe가 되어도 시그널 핸들러에서 안전하다는 뜻은 아니다. errno는 POSIX 스레드별 값이지만 성공 후 값으로 실패를 판정하지 않는다.

프로젝트에서 거리값과 측정 시각을 같은 mutex로 보호하고 g_running으로 종료를 요청한 뒤 join한다.
