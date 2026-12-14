# 실습 오류와 해결 기록

| 현상 | 확인할 것 |
|---|---|
| cc1: main.c No such file | 현재 폴더와 실제 파일명, Makefile 경로 |
| undefined reference | 구현 객체/라이브러리 링크 여부 |
| control reaches end of non-void function | 반환형에 맞는 return, pthread worker는 return NULL 등 |
| rmmod: Module not currently loaded | lsmod로 실제 적재 상태 확인 |
| LED 일부만 켜짐 | GPIO 매핑 및 공통 GND; 실제 프로젝트에서 GND 연결 누락 수정 후 점등 확인 |
| /dev/kmsg 쓰기 실패 | 접근 권한, 쉘 리다이렉션 권한 |
| make: Makefile 없음 | 프로젝트 app 또는 해당 drivers 폴더에서 실행 |
| 재부팅 후 게임 실행 불가 | overlay / 모듈 / 장치 파일 확인 |
| 동일한 파일명에 (1), (2) | GitHub 업로드 시 폴더 구조 유지 |

## /dev/kmsg 실습
open(O_WRONLY) → write → close로 메시지를 보낼 수 있다. 읽기는 커널 로그의 특성과 권한을 확인하고 O_NONBLOCK에서 EAGAIN, EINTR, EPIPE를 구분한다. 테스트 메시지는 최소한으로 사용한다.

## Raspberry Pi 재부팅 이후
```bash
lsmod | grep -E 'devtest|hcsr04test|buzzertest'
sudo dtoverlay -l
ls -l /dev/mydev* /dev/myhcsr04 /dev/mybuzzer
```

프로젝트 v4.0은 app 폴더에서 bash setup.sh 실행 후 sudo ./start로 1200점 및 exit code 0이 확인됐다. setup.sh는 중복 설정을 방지하지 않으므로 초기 상태에서만 실행한다.

이 기록은 확인된 사용자 실습 로그와 일반적인 점검 방법을 구분하여 정리했다. 모든 오류의 원인을 재현한 것은 아니다.
