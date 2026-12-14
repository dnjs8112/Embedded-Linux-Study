# C Toolchain / Makefile

전처리 → 컴파일 → 어셈블 → 링크. gcc는 여러 단계를 묶는 드라이버이다.

```bash
gcc -E main.c -o main.i
gcc -S main.c -o main.s
gcc -c main.c -o main.o
gcc main.o -o app
```

aarch64-linux-gnu-gcc는 AArch64 Linux 대상으로 사용하는 GCC toolchain이다. 호스트와 대상 아키텍처가 다르면 크로스 컴파일이 된다.

## Makefile

```makefile
CC = gcc
CFLAGS = -Wall -O2
app: main.o util.o
	$(CC) -o $@ $^
main.o: main.c
	$(CC) $(CFLAGS) -c -o $@ $<
util.o: util.c
	$(CC) $(CFLAGS) -c -o $@ $<
.PHONY: clean
clean:
	rm -f app main.o util.o
```

$@는 타깃, $^는 전체 일반 의존성(중복 제거), $<는 첫 의존성. recipe 앞에는 탭을 사용한다. make는 파일 시간과 의존관계로 필요한 작업을 결정한다.

## 라이브러리

정적 라이브러리: ar crv libutil.a util.o; nm으로 심볼 확인. 링크 시 필요한 객체가 실행 파일로 들어간다. 아카이브 내부 헤더와 정렬 패딩이 있어 객체 파일 크기의 단순 합과 다를 수 있다.

공유 라이브러리: -fPIC, -shared로 빌드하고 실행 시 동적 로더가 찾는다. LD_LIBRARY_PATH는 환경변수 기반 검색 경로, ldconfig는 공유 라이브러리 캐시/링크 관리.

undefined reference는 링크할 정의가 없을 때 발생한다. 헤더 선언만으로 구현이 링크되는 것은 아니다.
