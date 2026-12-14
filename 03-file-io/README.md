# 파일 I/O와 시스템콜

| 저수준 POSIX | C 표준 I/O |
|---|---|
| open / close | fopen / fclose |
| read / write | fread / fwrite |
| int fd | FILE * |
| 바이트 개수 반환 | 처리한 원소 개수 반환 |

open의 O_CREAT 사용 시 mode 인자가 필요하다. O_TRUNC는 기존 파일 길이를 0으로 만든다. read는 양수면 실제 바이트 수, 0이면 EOF, -1이면 오류(errno). write는 요청보다 적은 바이트를 쓸 수 있다.

## 파일 복사 실습

open/read/write 흐름: 원본 열기 → 대상 열기 → 반복 read → 읽은 만큼 write(부분 쓰기 고려) → close.

fread/fwrite 기반 과제에서는 stat 또는 fstat으로 파일 크기를 얻고 block_size를 기준으로 반복 횟수와 나머지를 계산한다.
- 반복 횟수 = size / block_size
- 나머지 = size % block_size
- fread(buf, block_size, 1, fp)는 성공한 블록 수 반환.
- 마지막 블록은 나머지 크기로 처리.
- MAX_BLOCK_SIZE=4096 예제에서는 입력 범위를 검사한다.

파일이 실행 중 변경되거나 일반 파일이 아닌 경우에는 크기 기반 복사가 그대로 성립하지 않을 수 있다.

참고: https://man7.org/linux/man-pages/man2/read.2.html
