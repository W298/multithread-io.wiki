## Read Call Task Overhead

> [!NOTE]
> 파일 크기가 커질수록 ReadFile에 소요되는 시간이 Linear 하게 증가한다. CreateFile의 경우 파일 크기에 연관되어 있지 않다. 단순히 읽어들일 바이트 수에 영향을 받는 것으로, 디스크 읽기 속도와는 무관하다.  
> ReadFile, CreateFile 을 커널이 처리하는 속도보다 훨씬 빠르게 Call 할 경우, 병목이 생겨 Waiting 이 걸린다.

```
File distribution: IDENTICAL
File size: 4 KiB
File compute time: 0.048828 ms ~ 4.882812 ms, Mean(0.390625 ms), Variance(0.390625 ms)
Total file size: 3.9GiB (100만개)
```

### File Size

![](img/Read-Call-Task-Overhead/1.png)  

가로 축은 파일 크기 (512 * N Byte), 세로 축은 ReadFile 함수가 리턴되기까지 걸린 시간이다.

| Size   | CF  | RF   |
| ------ | --- | ---- |
| 512MiB | 0.1 | 56   |
| 128MiB | 0.1 | 15   |
| 32MiB  | 0.1 | 4.3  |
| 8MiB   | 0.1 | 0.97 |
| 1MiB   | 0.1 | 0.15 |
| 256KiB | 0.1 | 0.08 |
| 64KiB  | 0.1 | 0.06 |
| 16KiB  | 0.1 | 0.05 |
| 4KiB   | 0.1 | 0.05 |
| 1KiB   | 0.1 | 0.05 |
| 512B   | 0.1 | 0.04 |

파일 크기가 커질수록 ReadFile에 소요되는 시간이 Linear 하게 증가한다.  
CreateFile의 경우 파일 크기에 연관되어 있지 않다.

SATA 기반 SSD에서 테스트했을 때와, NVMe 기반 SSD에서 테스트했을 때의 ReadFile에 걸린 시간이 동일한 것으로 보아,  
디스크 속도와는 관련이 없다고 볼 수 있다. 읽어들일 바이트 수를 줄일 경우, 그 바이트 수만큼만 시간이 걸린다.

### File Count

#### ReadFile Call

![](img/Read-Call-Task-Overhead/2.png)  

![](img/Read-Call-Task-Overhead/3.png)  
*<싱글 쓰레드 - 4KiB 100만개, 3.9GiB>*

처음의 ReadFile Call은 `0.1ms` 였으나, 시간이 지나면서 위와 같이 커널에 병목현상이 생겨 `0.1ms -> 1.2ms`로 증가하였다.  
이전 ReadFile Call을 커널이 처리하기 전에 너무 많이 Call이 되면서 Waiting이 발생하는 문제이다.

보라색 부분이 Waiting이 걸려 진행이 안되고 있는 것이다.

더욱 빠르게 ReadFile Call을 보내면 이러한 현상이 더 두드러지는데,

![](img/Read-Call-Task-Overhead/4.png)  

![](img/Read-Call-Task-Overhead/5.png)  

*<16쓰레드 - 4KiB 100만개, 3.9GiB>*

위와 같이 16쓰레드로 더욱 빠르게 ReadFile Call을 보내보았더니, ReadFile Call이 `0.1ms -> 28ms` 로 *매우* 증가한 것을 확인할 수 있다.

#### CreateFile Call

![](img/Read-Call-Task-Overhead/6.png)  

*<16쓰레드 - 4KiB 100만개, 3.9GiB>*

위는 이전과 동일한 테스트인데, 초반에 ReadFile Call이 커지기 이전의 모습이다.  
싱글쓰레드로 ReadFile Call을 했을 시에는 `0.1ms`가 걸렸으나,  
멀티쓰레드로 Call 했을 시에는 위와 비슷한 이유로 `0.1ms -> 0.7ms`가 걸렸다.

즉, **ReadFile Call 보다는 아니지만**, CreateFile Call 또한 단일 시간 당 처리할 수 있는 양의 한계가 있다고 볼 수 있다.