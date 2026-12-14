# 커널 모듈

적재형 모듈(.ko)은 실행 중 커널에 삽입/제거할 수 있다. built-in은 커널 이미지에 포함된다.

```bash
make
sudo insmod devtest.ko
lsmod
sudo dmesg | tail -20
sudo rmmod devtest
```

module_init/module_exit는 빌드 방식에 따라 다른 초기화 및 종료 등록으로 이어진다. 적재형 모듈에서는 init_module/cleanup_module 진입점으로 연결되며 built-in의 initcall 섹션은 초기화 단계에서 사용된다. built-in 종료 코드는 일반적인 모듈 unload 용도로 호출되지 않는다. 실제 매크로 확장은 해당 커널 소스의 include/linux/module.h 및 init.h를 확인한다.

THIS_MODULE은 현재 모듈을 참조한다. file_operations.owner에 지정하면 열린 파일 등 사용 중 모듈 수명 보호에 활용된다.

## 모듈 파라미터
module_param 및 module_param_array로 적재 시 값을 전달할 수 있다. 0644 같은 권한은 sysfs 접근을 설정하고 0이면 해당 파라미터를 sysfs에 노출하지 않는다. 배열 일부 값만 전달하면 나머지 기본값이 유지될 수 있으며 count는 전달된 원소 수를 추적하는 데 사용한다.

재부팅 시 동적으로 적재한 모듈은 사라진다. 디스크의 .ko 파일과 커널에 적재된 상태를 구분한다.
