# Embedded Linux Study

Raspberry Pi 5 · AArch64 · C · Linux 6.6 계열 학습 기록

2026년 11~12월 교육 중 질문과 실습 기록을 바탕으로 정리한 복습용 지식 저장소. 원본 강의자료 전체가 아니라 확인 가능한 학습 내용을 재구성한 노트이며 예제 코드는 별도 실행 검증이 필요하다.

| 순서 | 학습 주제 |
|---|---|
| 01 | [리눅스 기본 명령어와 권한](01-linux/README.md) |
| 02 | [C Toolchain, Makefile, 라이브러리](02-toolchain/README.md) |
| 03 | [파일 I/O와 시스템콜](03-file-io/README.md) |
| 04 | [프로세스와 시그널](04-process/README.md) |
| 05 | [스레드와 동기화](05-thread/README.md) |
| 06 | [부팅과 커널](06-kernel/README.md) |
| 07 | [커널 메모리 관리](07-memory/README.md) |
| 08 | [VFS와 파일시스템](08-vfs/README.md) |
| 09 | [커널 모듈](09-module/README.md) |
| 10 | [문자 디바이스 드라이버](10-driver/README.md) |
| 11 | [IRQ, 원자변수, Wait Queue](11-irq/README.md) |
| 12 | [Platform Driver와 Device Tree](12-platform-dt/README.md) |
| 13 | [GPIO, 초음파, PWM](13-hardware/README.md) |
| 14 | [실습 오류 해결](TROUBLESHOOTING.md) |
| 15 | [시험 및 복습](REVIEW.md) |

## 전체 구조

```mermaid
flowchart TD
 A["C APP / User Space"] --> B["libc / syscall"]
 B --> C["Kernel Space"]
 C --> D["VFS / file_operations"]
 D --> E["Character Driver"]
 E --> F["GPIO / IRQ / PWM"]
 F --> G["Hardware"]
 G -->|이벤트 / 측정| E
 E -->|return / copy_to_user| A
```

## 프로젝트

[Distance-Pattern-Game](https://github.com/dnjs8112/Distance-Pattern-Game): 프로세스, 시그널, 스레드, 커널 모듈과 실제 하드웨어를 연결한 프로젝트. 접근 권한이 있는 사용자만 열람할 수 있다.
