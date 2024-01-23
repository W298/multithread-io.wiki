## Tasks

> [!NOTE]
> `SimType` 에 따라서 아래 Task 메서드를 수행할 수도, 또는 지정된 다른 메서드를 수행할 수도 있으나, 기본적인 매커니즘은 동일함

### ReadCall Task

- `CreateFile` 로 파일 핸들 열기
- 파일 사이즈를 받아 버퍼 Allocation
- Overlapped IO의 경우 IOCP로 결과를 통보받기 위해 Port 생성
- 위에서 만든 Object들을 map에 삽입
- `ReadFile` 로 파일 읽기 수행

### Completion Task

- ReadCall Task에서 만든 IOCP를 이용해 Port에 완료 통보가 올 때까지 Waiting

### Compute Task

- ReadCall Task에서 할당한 버퍼를 읽어와 Compute할 시간을 확인하고, 그 시간만큼 Checksum 연산을 수행
- UseDefinedComputeTime 이 FALSE 일 경우, `g_computeLoopCount` 만큼만 수행
- 수행 이후 할당해둔 버퍼 Release, 파일 핸들 닫음
- 만일 마지막 파일의 Compute Task였을 경우, 다른 모든 쓰레드에게 종료 코드를 송신