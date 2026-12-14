# Raspberry Pi GPIO / 초음파 / PWM

LED는 GPIO 출력을 이용해 켜고 끈다. KEY는 입력 변화에 대한 IRQ로 이벤트를 알린다. HC-SR04는 Trigger와 Echo 펄스폭을 이용해 거리를 추정한다.

초음파 계산: cm ≈ echo_us / 58.0. 실제 음속은 온도 등의 영향을 받는다. Echo의 5V 신호는 Pi GPIO에 직접 연결하지 않고 적절한 레벨 변환을 사용한다.

```mermaid
sequenceDiagram
 participant A as Sensor thread
 participant D as Driver ioctl
 participant H as HC-SR04
 A->>D: GET_DIST
 D->>H: Trigger
 H-->>D: Echo edges / IRQ
 D-->>A: copy_to_user + return
 A->>A: cm 계산 및 공유값 갱신
```

PWM 부저: period_ns = 1,000,000,000 / freq_hz. 50% duty 예에서는 duty_cycle = period / 2. APP의 sleep_ms는 음의 지속 시간을, PWM 주파수는 음높이를 결정한다.

게임의 실제 하드웨어 배치와 실행 방법은 [프로젝트 README](https://github.com/dnjs8112/Distance-Pattern-Game) 참조.

시간 제어 복습: CLOCK_MONOTONIC 절대 목표 시각을 사용한 1초 입력 슬롯, 센서 측정 후 100ms 대기, 센서 응답 timeout 100ms, 측정값 최대 허용 나이 250ms는 각각 별개의 의미이다. 일반 Linux 스케줄링에서 정확한 실시간 주기를 보장하는 것은 아니다.
