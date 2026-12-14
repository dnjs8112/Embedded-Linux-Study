# 커널 메모리 관리

물리 메모리는 페이지 단위로 관리되고 가상 주소와 물리 주소는 MMU 매핑을 통해 연결된다.

예제 계산: 256MiB / 4KiB = 65,536페이지. 페이지 구조체 크기를 40B라고 가정하면 메타데이터는 2,621,440B = 2.5MiB. 실제 struct page 크기와 페이지 크기는 커널 구성에 따라 달라진다.

| API | 의미 |
|---|---|
| alloc_pages | 2^order개의 연속 물리 페이지 할당 |
| kmalloc | 작은 커널 메모리 할당, 물리적으로 연속인 영역 |
| vmalloc | 가상 주소상 연속, 물리적으로 불연속 가능 |
| kmap / kmap_local_page | 필요한 페이지를 커널 주소로 매핑 |
| kmap_atomic | 오래된 코드에서 볼 수 있는 제한적 매핑 API |

GFP_KERNEL은 sleep 가능한 문맥에서 사용한다. GFP_ATOMIC은 sleep하지 않는 할당이 필요한 문맥에서 사용하지만 성공을 보장하지 않는다. DMA zone은 장치 주소 접근 제약과 관련된다.

kmap 계열의 세부 제약은 커널 버전과 API에 따라 다르며 신규 코드에서는 kmap_local_page 등을 검토한다. 매핑과 메모리 할당을 구분한다.

참고: https://docs.kernel.org/mm/highmem.html
