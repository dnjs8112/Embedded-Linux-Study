# IRQ, Atomic, Wait Queue

## KEY 이벤트 처리
```mermaid
flowchart TD
 A[버튼 falling edge] --> B[key_isr]
 B --> C[atomic_set flag=1]
 C --> D[wake_up_interruptible]
 D --> E[device_read]
 E --> F[atomic_xchg flag=0]
 F --> G[copy_to_user K]
```

Atomic 플래그는 이벤트 유무를 표시한다. atomic_xchg로 이전 값 읽기와 초기화를 한 연산으로 수행한다. 이벤트 여러 개가 하나로 합쳐질 수 있어 카운터 또는 큐와는 다르다.

Blocking read: wait_event_interruptible로 조건이 충족될 때까지 대기하며 IRQ가 깨운다. Non-blocking: 이벤트가 없으면 -EAGAIN 즉시 반환. 사용자 공간에서는 일반적으로 -1과 errno로 관찰한다.

wait_event_interruptible_timeout은 시간 제한을 둔다. 조건 충족 시 양수, 시간 초과 시 0, 시그널로 중단 시 음수 오류가 반환될 수 있다.

## 실행 문맥
hard IRQ에서는 sleep 불가. 스핀락은 잠금 동안 sleep하지 않으며 mutex는 sleep 가능한 문맥에서 사용한다. threaded IRQ, workqueue, timer는 추가 학습 주제이며 현재 게임에 모두 구현한 것은 아니다.

참고: https://docs.kernel.org/driver-api/basics.html
