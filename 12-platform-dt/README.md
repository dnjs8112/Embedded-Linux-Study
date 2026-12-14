# Platform Driver / Device Tree

Device Tree는 하드웨어의 주소, IRQ, 연결 정보 등을 제공한다. compatible을 통해 장치와 드라이버가 매칭되면 probe가 실행된다.

```mermaid
flowchart LR
 A[DT overlay 적용] --> B[platform device]
 C[insmod] --> D[platform driver 등록]
 B --> E[compatible 매칭]
 D --> E
 E --> F[probe]
 F --> G[cdev / GPIO / IRQ 초기화]
 G --> H[APP에서 장치 open]
```

remove는 장치 연결 해제 시 리소스 정리 경로이다. probe 실패 시 이미 획득한 리소스를 적절히 해제해야 한다.

실습에서 dtoverlay로 my-pdev, my-hcsr04, my-buzzer를 적용하고 모듈을 적재했다. DTBO는 컴파일된 overlay 데이터이고 .ko는 커널 코드이다. mknod로 사용자 공간 접근 경로를 만든다.

재부팅 후 동적으로 적용한 overlay와 모듈 및 수동 장치 노드는 다시 설정이 필요할 수 있다. 게임의 setup.sh는 이 과정을 묶은 스크립트이다.

참고: https://docs.kernel.org/driver-api/driver-model/platform.html
