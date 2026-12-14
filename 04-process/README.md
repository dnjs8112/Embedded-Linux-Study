# 프로세스와 시그널

fork는 부모의 실행 흐름을 복제해 자식을 생성한다. 부모에서는 자식 PID, 자식에서는 0, 실패 시 -1을 반환한다. exec 계열은 현재 프로세스의 프로그램 이미지를 교체하며 성공하면 기존 코드로 돌아오지 않는다. waitpid는 자식의 종료 상태를 기다리고 회수한다.

```mermaid
flowchart TD
 A[부모 fork] --> B[부모 waitpid]
 A --> C[자식 execl]
 C --> D[새 프로그램 실행]
 D --> E[종료]
 E --> B
 B --> F[WIFEXITED / WEXITSTATUS]
```

## 시그널
signal은 단순 핸들러 설정, SIG_DFL, SIG_IGN에 사용 가능하다. sigaction은 핸들러, 마스크, 플래그를 명시적으로 설정할 수 있다. SIGINT는 일반적으로 터미널 Ctrl+C로 발생하며 SIGTERM은 종료 요청이다. SIGKILL은 잡거나 차단할 수 없다.

핸들러는 복잡한 작업 대신 volatile sig_atomic_t 종료 플래그를 설정하고 본래 흐름에서 자원을 정리하는 설계를 학습했다. pthread_sigmask는 현재 스레드의 차단 마스크를 설정하며 새 스레드는 생성자의 마스크를 상속한다. 차단과 무시는 다른 개념이다.

프로젝트 적용: launcher.c에서 fork/exec/waitpid, main.c에서 sigaction과 종료 정리. 부모만 대상으로 보내는 SIGTERM을 자식에게 전달하는 기능은 구현 범위 밖이다.

참고: https://man7.org/linux/man-pages/man2/sigaction.2.html
