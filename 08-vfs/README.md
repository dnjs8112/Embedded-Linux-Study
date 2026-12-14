# VFS와 파일시스템

| 객체 | 무엇을 표현하는가 |
|---|---|
| super_block | 마운트된 파일시스템의 정보 |
| inode | 파일 객체의 메타데이터 및 연산 |
| dentry | 디렉토리 이름과 inode의 연결, 경로 탐색 캐시 |
| file | 열린 파일의 상태, 오프셋, 플래그 및 연산 |

```mermaid
flowchart LR
 A[프로세스 fd table] --> B[struct file]
 B --> C[dentry]
 C --> D[inode]
 D --> E[super_block]
 B --> F[file_operations]
```

open으로 file 객체가 생성되거나 참조된다. dup/fork 등은 열린 파일 상태를 공유할 수 있다. inode/dentry/superblock은 open보다 먼저 존재하거나 캐시될 수 있으므로 항상 open 순간에 모두 만들어지는 것은 아니다.

ext2/3/4 학습 구조: 파티션 → 블록 그룹 → 슈퍼블록/그룹 디스크립터, 비트맵, inode table, 데이터 블록. ext3는 저널링, ext4는 extents 등 개선 기능을 제공한다. 구체적인 배치는 기능과 파일시스템 설정에 따라 달라진다.

참고: https://docs.kernel.org/filesystems/vfs.html
