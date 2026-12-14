# 커널과 부팅

Raspberry Pi 5 교육 환경: AArch64, Cortex-A76 4코어, Linux 6.6 계열.

부팅 흐름 개념: 펌웨어/부트로더 → config.txt 기반 구성 및 Device Tree → cmdline.txt의 커널 인자 → 커널 이미지 → 초기화 및 사용자 공간. 실제 부팅 순서는 펌웨어와 설정에 따라 다를 수 있다.

커널 소스 주요 디렉토리: kernel(핵심 실행 관리), drivers(장치), mm(메모리), fs(파일시스템).

## 태스크 생명주기
kernel_clone 등의 경로로 태스크 생성. kthreadd는 일반적으로 PID 2인 커널 스레드 생성 관리자이다. do_exit에서 종료 처리 후 부모가 wait 계열로 상태를 회수할 수 있으며, 종료된 자식이 회수 전 좀비 상태로 남을 수 있다. release_task는 태스크 정리 경로의 일부이다.

## 실행 문맥
프로세스 문맥에서는 조건에 따라 sleep 가능하다. hard IRQ 문맥은 일반적인 sleep이 불가하다. 사용자 공간 접근이나 GFP_KERNEL 할당은 실행 문맥을 확인해야 한다.

참고: https://docs.kernel.org/
