NCQ (Native Command Queuing)

NVMe 는 여러개의 Command Queue 를 가지고 있어 더욱 효율적으로 병렬적으로 처리가 가능...

https://en.wikipedia.org/wiki/Native_Command_Queuing#cite_note-ahci-nvme-17
https://sata-io.org/sites/default/files/documents/NVMe%20and%20AHCI%20as%20SATA%20Express%20Interface%20Options%20-%20Whitepaper_.pdf

SSD 는 내부적으로 여러 개의 NAND 플래시로 이루어져 있다.  
이러한 NAND 플래시를 동시에 처리할 수 있게 해주는 것이 채널로 구성된다.

https://csmylov.blogspot.com/2017/02/ssd_27.html
https://www.cactus-tech.com/resources/blog/details/solid-state-drive-primer-8-controller-architecture-channels-and-banks/

HDD 는 SSD 와 달리 병렬 처리가 불가능하기 때문에  
파일 크기가 커서 여러개의 IO가 겹치는 상황에서 아무리 ReadFile Call 을 빠르게 보내도 의미가 없다.

Overlapped IO (HDD)

하지만 HDD 에서는 상황이 좀 다르다.

*512MB 40개 (전체 Read 96729 ms)*

실제로 테스트해보면 하나씩 잘라서 보내는 것이 더 빠른 결과를 보여주는데,  
이는 NCQ 로 인해서 큐에 들어온 섹터 명령을 전부 재정렬하는 데에 시간이 상당히 걸려 나타나는 현상으로 보인다.  
파일 크기가 클 수록 이는 더 크게 차이가 날 것이다.

결론적으로 HDD 에서 Overlapped IO를 사용할 시에는 디스크 속도보다 빠르게 ReadFile Call을 보내줄 경우, 오히려 성능이 낮아지는 문제가 발생할 수 있다.