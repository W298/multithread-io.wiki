## Memory Mapped File

> [!NOTE]
> page size와 동일하거나 작은 파일 사이즈를 가지고, ReadFile, CreateFile 로 인해 커널에 병목이 생길만큼의 파일 개수를 처리해야 할 경우,
> Memory Mapped File을 사용하는 것이 최적이다.

Memory Mapped File은 Read 시간이 따로 존재하는 것이 아닌 해당 페이지에 접근할 시에 Page Fault가 발생하여 로드된다.  
그러므로 먼저 기존 ReadFile Call과의 비교를 위해서는, Compute Task를 수정해야 한다.

기존에는 Pre-define 된 시간동안 Compute를 진행하는 것으로 했으나,  
MMAP은 순수히 Compute 하는 시간을 분리할 수 없기 때문에 파일 크기에 비례하는 작업을 수행하는 것으로 변경하였다.

작업은 Check Sum을 50번 구하는 코드로 구성하였다. 작업이 변경되었기 때문에 Optimal Role 비율도 달라졌을 것이다.

### Small File Size

```
File distribution: EXP
File size: 1024 ~ 1048576, Mean(4096), Variance(1048576)
File compute time: 0.048828 ms ~ 4.882812 ms, Mean(0.390625 ms), Variance(0.390625 ms)
Total file size: 33.332114 MiB (1만개)
```

```
[READFILE]
12/12 - 387ms
9/15 - 355ms
8/16 - 365ms
```

현재 상황에서는 9/15 쓰레드가 최적의 값을 보인다.

```
[MMAP]
16쓰레드 - 404ms
24쓰레드 - 326ms
32쓰레드 - 337ms
```

MMAP 으로 테스트해 보았는데, 24쓰레드에서 가장 좋은 값을 보였다.  
동일 쓰레드 수로 비교해 보아도, MMAP이 일반적인 Read 방식보다 빠르다.

그 이유를 알아보기 위해 4KiB 1만개를 가지고 테스트해 보았다.

**1. ReadFile Call을 할 필요가 없다.**

기존 방식 중 Optimal 한 비율로 작업했을 때에도 크면 `1.6ms` 까지 나오기도 했다. 이 수치를 절약할 수 있다.  
그러므로 파일의 개수가 매우 많아질 경우 *매우* 유리해질 가능성이 높다.

![](img/Memory-Mapped-File/1.png)  
*<READFILE - 4KiB 1만개>*

기존 방법으로 Task를 수행하는 시간만 계산해 보면 `0.635ms + 0.201ms = 0.836ms` 정도이다.

![](img/Memory-Mapped-File/2.png)   
*<MMAP - 4KiB 1만개>*

MMAP을 사용하면 전체 Task를 수행하는 시간이 `0.725ms` 정도로 비슷하거나 조금 더 빠르다. 작업 간 전환이 없기 때문에 더욱 유리하다.

**2. Page fault 처리가 꽤 빠르다.**

![](img/Memory-Mapped-File/3.png)   
*<READFILE - 4KiB 1만개>*

Read Latency는 4KiB 기준으로 `0.1ms` 전후로 나온다.

![](img/Memory-Mapped-File/4.png)  
*<MMAP - 4KiB 1만개>*

Page Fault는 `0.02ms ~ 0.09ms` 정도로 대개 Read latency 보다 빠르다.

**3. 매커니즘이 간단하다.**

한 번의 Task로 처리가 가능하기 때문에, 따로 Task 간의 Sync를 맞출 필요가 없다. 결과적으로 락을 덜 사용할 수 있다.  

![](img/Memory-Mapped-File/5.png)  
*<READFILE - 4KiB 1만개>*

![](img/Memory-Mapped-File/6.png)  
*<MMAP - 4KiB 1만개>*

### Large File Size

```
File distribution: EXP
File size: 1024 ~ 4194304, Mean(524288)
File compute time: 0.048828 ms ~ 4.882812 ms, Mean(0.390625 ms), Variance(0.390625 ms)
Total file size: 4999.639139 MiB (1만개)
```

큰 파일의 경우 기존 방법으로 진행 시, CPU가 노는 문제가 발생했었다. 하지만 Compute 작업이 *밀린 것*은 아니다.

MMAP으로 이를 테스트해 보았는데, 파일 사이즈가 커지니 page fault를 처리하느라 다음 작업을 처리하는 것이 늦어지는 현상이 발생하였다.

Overlapped IO와는 달리 MMAP은 처리 도중 page fault가 발생하기 때문에 동기적으로 작동하는 것과 같다.  
그래서 오히려 MMAP으로 처리하는 것이 느린 결과를 보였다.

![](img/Memory-Mapped-File/7.png)   
*<24쓰레드 - READFILE (9383.28ms)>*

```
[READFILE]
16쓰레드 - 9380.02ms
8쓰레드 - 9377.42ms
4쓰레드 - 9378.26ms 
```

![](img/Memory-Mapped-File/8.png)  
*<24쓰레드 - MMAP (9455.10ms)>*

```
[MMAP]
32쓰레드 - 9464.34ms 
16쓰레드 - 9460.73ms 
8쓰레드 - 9512.90ms 
```

### Page fault and File Size

![](img/Memory-Mapped-File/9.png)  
*<싱글쓰레드 - 512MiB>*

![](img/Memory-Mapped-File/10.png)  
*<싱글쓰레드 - 32MiB>*

![](img/Memory-Mapped-File/11.png)   
*<싱글쓰레드 - 256KiB, 64KiB, 16KiB, 4KiB>*

Page의 크기 (16KiB) 만큼 잘려서 page fault가 발생하게 된다.  
중간 중간 잘리는 것이 생각보다 커 보이지 않을 수 있으나, %로 계산을 해보면...

| Size   | Per |
|--------|-----|
| 64KiB  | 14% |
| 256KiB | 16% |
| 1MiB   | 14% |
| 8MiB   | 26% |
| 32MiB  | 29% |

상당한 시간을 차지하고 있음을 알 수 있다.

![](img/Memory-Mapped-File/12.png)  

또한 Gap이 작업이 진행되면서 점점 커지기 때문에 512MiB의 경우 Gap 하나가 최대 `0.7ms`가 된다.  
즉, 싱글쓰레드로 작업할 경우 page size 와 같은 크기의 파일을 Memory Mapped File로 가져올 때가 Optimal하다.

멀티쓰레드로 작업할 경우 이러한 고민을 좀 덜 수 있는데,

![](img/Memory-Mapped-File/13.png)  
*<2쓰레드 - 512MiB>*

위와 같이 Gap을 매울 수 있기 때문에, MMAP을 사용한 처리는 멀티쓰레드가 유리하다.