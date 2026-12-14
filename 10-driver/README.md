# 문자 디바이스 드라이버

문자 장치는 read/write/ioctl 등을 통해 접근한다. 블록 장치는 블록 I/O, 네트워크 장치는 네트워크 스택과 패킷 중심의 인터페이스를 제공한다.

## 연결 과정
```mermaid
flowchart LR
 A["open(/dev/mydev)"] --> B["major/minor"]
 B --> C["cdev"]
 C --> D["file_operations"]
 D --> E["device_read / device_ioctl"]
 E --> F["copy_to_user / return"]
```

mknod는 장치 파일을 생성하고 insmod는 드라이버를 적재한다. 장치 번호가 드라이버의 등록 범위와 일치해야 한다.

실습 예: major=120, minor 시작=0, 개수=4. dev_t, MKDEV, cdev_init/cdev_add, register_chrdev_region 등을 통해 등록. 실제 API와 오류 정리 순서는 구현 확인.

device_read의 예: MAX_BUF=26일 때 요청 count와 비교해 rlen=min(26,count). read 10바이트 요청이면 최대 10, 30바이트 요청이면 최대 26을 반환하는 구현이었다. copy_to_user 반환값은 복사되지 못한 바이트 수이며 실패는 -EFAULT로 처리할 수 있다. 파일 오프셋과 EOF 처리는 별도 설계에 따른다.

ioctl의 _IO, _IOR, _IOW는 명령 번호와 데이터 방향을 표현한다. 사용자/커널 포인터를 직접 동일하게 취급하지 않는다.

참고: https://docs.kernel.org/driver-api/
