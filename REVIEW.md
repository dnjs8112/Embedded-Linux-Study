# 시험 및 프로젝트 설명 대비

## 설명할 수 있어야 하는 질문
- [ ] 파일 권한 755와 umask 0022의 차이
- [ ] 컴파일과 링크의 차이, Makefile $@ / $^
- [ ] read/write와 fread/fwrite 반환값 차이
- [ ] fork / exec / waitpid의 연결
- [ ] signal / sigaction / pthread_sigmask의 차이
- [ ] pthread_create / join, mutex와 semaphore
- [ ] reentrant와 MT-Safe의 차이
- [ ] 커널 문맥과 hard IRQ에서 sleep 불가 이유
- [ ] kmalloc / vmalloc / alloc_pages / kmap의 선택
- [ ] VFS superblock / inode / dentry / file 연결
- [ ] 적재형 모듈과 built-in의 초기화
- [ ] major/minor와 cdev, file_operations
- [ ] atomic 이벤트와 wait queue, EAGAIN / timeout
- [ ] platform probe 및 Device Tree의 compatible 매칭
- [ ] 초음파 ioctl의 호출부터 반환까지 흐름
- [ ] 센서 스레드 종료와 디바이스 close 순서

## 학습 순서
11월 하순: 리눅스 기본, C toolchain, I/O 및 스레드.
12월 초: 커널·메모리, VFS, 모듈, 문자 드라이버.
12월 중순: 플랫폼 드라이버와 실제 하드웨어 통합 프로젝트.

확인 가능한 학습 기록을 중심으로 작성했으며 날짜별 모든 질문을 복원한 것은 아니다.

## 참고 자료
- https://man7.org/linux/man-pages/
- https://docs.kernel.org/
- https://github.com/raspberrypi/linux
