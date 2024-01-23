## Do Read Call Task as soon as possible

> [!NOTE]
> 파일 사이즈가 충분히 큰 경우에는 쓰레드 개수가 큰 의미를 부여하지 못하기 때문에, 쓰레드 개수를 줄여 자원을 절약하는 것이 이득이다.  
> 파일 사이즈가 충분히 작은 경우에는 쓰레드 개수를 늘려 디스크가 놀지 않고 작업하게 하여 시간을 단축시킬 수 있으나, 커널에 병목 현상이 생길 수 있으므로 이는 한계가 존재한다.  
> 따라서, 디스크가 파일을 Read 하는 데 걸리는 시간에 따라 쓰레드 개수를 정해야 한다.

디스크를 최대한으로 사용하기 위해서는 어떻게 해야 할까?

ReadFile Call 이 디스크가 읽는 속도보다 빠른 간격으로 들어와 디스크가 놀지 않게끔 빠르게 보내주어야 한다.  
항상 디스크 큐가 채워져 있고, 디스크가 지체없이 바로 다음 작업을 가져갈 수 있어야 한다.

![](img/Do-Read-Call-Task-as-soon-as-possible/1.png)  

SSD 의 경우 워낙 읽는 속도가 빠르고, 병렬로 처리가 가능하기 때문에  
ReadFile Call을 상당히 빠르게 보내주어야 Full-Load 를 기대할 수 있다.

최대한 빠르게 큐를 채워주기 위해서는, ReadFile Call을 빠르게 전부 먼저 보내고 그 다음에 Compute 작업을 해야 한다.  
ReadFile Call을 빠르게 보내기 위해서는 쓰레드 개수를 늘리면 되고, Compute 이전에 전부 Call을 보내버리면 된다.

결과는 파일의 사이즈에 따라서 나뉜다.

### Large File Size

```
File distribution: EXP
File size: 1024 ~ 4194304, Mean(524288)
File compute time: 0.048828 ms ~ 4.882812 ms, Mean(0.390625 ms), Variance(0.390625 ms)
Total file size: 4999.639139 MiB (1만개)
```

![](img/Do-Read-Call-Task-as-soon-as-possible/2.png)  
![](img/Do-Read-Call-Task-as-soon-as-possible/3.png)  
*<10000개, 5GB / 16쓰레드 (9382.308006 ms)>*

위 그림을 보면 CPU 는 놀고, 디스크는 열심히 일하는 문제가 발생했음을 알 수 있다.

파일의 크기가 상당히 큰 경우,  
아무리 SSD가 빠르다고 해도 ReadFile Call 을 하는 것보다 파일을 읽는 데에 훨씬 많은 시간이 소비되기 때문에  
후반으로 가면 파일이 다 읽혀지기를 기다리기에 Computing 작업간의 Gap이 생기게 된다.

파일 크기가 크면 클수록 이 Gap이 더 커지게 된다.

![](img/Do-Read-Call-Task-as-soon-as-possible/4.png)  

ReadFile Call은 빠르게 보내졌으나, 결국 디스크가 파일을 읽는 속도는 이전에 테스트해 본 것처럼 순차적으로 읽었을 때와 비슷하다.  

Computing 을 막 시작하는 때에는 초반에 쓰레드들이 보내두었던 Call이 쌓여있어 이를 처리하느라 바쁘게 일한다.  
하지만 이후에는 겹치는 IO로 인해서 Latency가 높아지고, 결국 파일이 읽혀야 처리가 가능하기에 Gap이 생기게 되어 쓰레드가 놀게 된다.

그러므로 무작정 ReadFile Call을 쓰레드를 늘려서 빠르게 보내 봤자, 큰 파일에서는 일정시간 이후 쓰레드가 놀아버리는 문제가 발생한다.

그러면 쓰레드가 놀지 않으면서 디스크가 Full-Load 되는 적정 쓰레드 개수가 존재하지 않을까?

![](img/Do-Read-Call-Task-as-soon-as-possible/5.png)    
*<10000개, 5GB / 4쓰레드 (9377.736092 ms)>*

![](img/Do-Read-Call-Task-as-soon-as-possible/6.png)   
*<10000개, 5GB / 2쓰레드 (9379.302979 ms)>*

![](img/Do-Read-Call-Task-as-soon-as-possible/7.png)  
*<10000개, 5GB / 싱글쓰레드 (9377.556801 ms)>*

쓰레드 개수를 줄여 보았다. 쓰레드 개수를 줄여도 거의 동일하거나 심지어 약간 더 빠른 결과가 나왔다.  
약간 빠른 이유는 context switch overhead 가 줄어들기 때문으로 볼 수 있을 것 같다.

![](img/Do-Read-Call-Task-as-soon-as-possible/8.png)  

![](img/Do-Read-Call-Task-as-soon-as-possible/9.png)  

![](img/Do-Read-Call-Task-as-soon-as-possible/10.png)  

쓰레드 개수가 줄어들수록, 위처럼 실제로 ReadFile Call 이 끝나는 시간이 늦어진 것은 확실하다.  
4쓰레드 - `1820ms` / 2쓰레드 - `2222ms` / 싱글쓰레드 - `2970ms`

![](img/Do-Read-Call-Task-as-soon-as-possible/11.png)  

![](img/Do-Read-Call-Task-as-soon-as-possible/12.png)  

하지만 위처럼 결국 마지막 파일이 처리되기 시작하는 시간이 같다. 마지막 파일의 읽기가 끝난 순간이 같다는 것이다.

아무리 ReadFile Call 이 빨라졌다고 해도, 디스크가 처리하는 속도보다 더 빠른 속도로 ReadFile Call 이 들어오게 되어 겹치는 양이 해소가 되지 않기에 계속 Latency가 늘어나게 되고, 결과적으로 마지막 파일의 경우 꽤 빠르게 Call 요청이 들어왔음에도 불구하고 매우 느리게 처리된다.

이는 디스크의 읽기 속도 한계 때문에 발생하는 문제로, 해결은 사실상 불가능하다.

하지만 큰 파일의 부분만으로도 Computing 이 가능할 경우, 큰 파일을 작게 나누어 처리하면 Computing 시작 시간을 단축시킬 수는 있다.

### Small File Size

```
File distribution: EXP
File size: 1024 ~ 1048576, Mean(4096), Variance(1048576)
File compute time: 0.048828 ms ~ 4.882812 ms, Mean(0.390625 ms), Variance(0.390625 ms)
Total file size: 33.332114 MiB (1만개)
```

![](img/Do-Read-Call-Task-as-soon-as-possible/13.png)  
![](img/Do-Read-Call-Task-as-soon-as-possible/14.png)   
*<10000개, 33 MiB / 4쓰레드 (1844.8245ms)>*

파일 사이즈를 작게 잡았더니 CPU가 바쁘게 일하고 디스크가 노는 문제가 발생하였다.

이번에는 CPU가 ReadFile Call 하는 속도가 디스크가 읽는 속도를 따라잡지 못하여 디스크 큐가 계속 비는 문제가 발생하였다.  
위에서 볼 수 있듯이 디스크 Operation이 드문드문 빠져있다.

그래서 쓰레드의 개수를 늘려 ReadFile Call을 빠르게 보낼 필요가 있다.

![](img/Do-Read-Call-Task-as-soon-as-possible/15.png)  
*<10000개, 33 MiB / 16쓰레드 (607.7515ms)>*

16쓰레드로 테스트해 보았는데 비약적인 성능 향상이 있었다. 이에는 두가지 이유가 있는데,
1. 4쓰레드로 했을 때보다 ReadFile Call 완료 시간이 `200ms` 정도 빨라졌다.  
2. 16쓰레드로 작업을 처리하니 4쓰레드로 처리하는 것보다 Compute Time을 단축시킬 수 있었다.

그러면 더 많은 쓰레드를 이용하면 더 많은 성능 향상을 기대할 수 있지 않을까?

![](img/Do-Read-Call-Task-as-soon-as-possible/16.png)   
*<10000개, 33 MiB / 32쓰레드 (542.4941ms)>*

32쓰레드로 테스트해 보았는데, 이때는 비약적인 성능 향상이 있지는 않았다.

그 이유를 분석해 보았더니, 뒤의 Compute 부분은 확실히 쓰레드가 많아 빠르게 처리되었지만, ReadFile Call 이 완료되는 시간은 비슷하거나 오히려 더 느려졌다.

그 이유는 커널이 단위 시간 당 처리할 수 있는 Operation 에 한계가 있어, 아무리 빠르게 많이 CreateFile / ReadFile을 보내도  
결국 커널이 이전 작업을 처리하기까지 쓰레드가 Waiting을 하기 때문에 성능 향상이 이루어지지 못한 것이다.

간단히 말하면 커널에서 병목 현상이 생긴 것이다.

![](img/Do-Read-Call-Task-as-soon-as-possible/17.png)  
*<10000개, 33 MiB / 32쓰레드>*

실제로 위를 보면 쓰레드에 보라색으로 칠해진 곳에서 Waiting 을 하고 있다. CreateFile 을 바로 처리하지 못하고 기다리고 있는 것이다.

결국 단위 시간당 2배 만큼 Read Call Task 를 보냈으나, 이에 소요되는 시간이 `1.2177ms` 로 이전보다 (`0.6461ms`) 2배가 되면서 성능 향상이 이루어지지 못한 것이다.

결론적으로,
파일 사이즈가 충분히 큰 경우에는 쓰레드 개수가 큰 의미를 부여하지 못하기 때문에, 오히려 쓰레드 개수를 줄여 자원을 절약하는 것이 이득이다.  
파일 사이즈가 충분히 작은 경우에는 쓰레드 개수를 늘려 디스크가 놀지 않고 작업하게 하여 시간을 단축시킬 수 있으나, 커널에 병목 현상이 생길 수 있으므로 이는 한계가 존재한다.  
따라서, 디스크가 파일을 Read 하는 데 걸리는 시간에 따라서 쓰레드 개수, ReadFile Call 타이밍을 정하는 것이 Optimal 하다.