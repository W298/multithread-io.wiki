## Multithread Sync vs Overlapped IO

> [!NOTE]
> 파일 사이즈가 클수록 동기식보다 Overlapped IO가 유리해진다.
> Compute time 이 길수록 Overlapped IO가 유리하나, 총 쓰레드 수가 작을 경우 비슷하거나 오히려 나쁠 수 있다. 하지만 총 쓰레드 수가 늘어날수록 Overlapped IO가 유리해진다.

```
File Count: 50
File Size - Normal Dist (1MiB, 1KiB ~ 2MiB)
Compute time - Normal Dist (0.8ms, 0.05ms ~ 2.5ms)
```

**Sync**

![](img/Multithread-Sync-vs-Overlapped-IO/1.png)  
*<SYNC 4 Thread (28.33ms)>*

![](img/Multithread-Sync-vs-Overlapped-IO/21.png)
![](img/Multithread-Sync-vs-Overlapped-IO/31.png)  

```
Execution 55%
Sync 6%
IO 38%
```

동기로 읽기를 진행했을 경우, Waiting 하는 데에 38%를 사용하고 있다.

**Overlapped IO**

![](img/Multithread-Sync-vs-Overlapped-IO/4.png)  
*<Overalpped IO 1 Read / 3 Compute (21.62ms)>*

![](img/Multithread-Sync-vs-Overlapped-IO/51.png)
![](img/Multithread-Sync-vs-Overlapped-IO/61.png)  

```
Execution 79%
Sync 18%
IO 1%
Preemption 2%
```

Overalpped IO를 사용하면 동기로 진행했을 때보다 Execution %가 높아진 것을 확인할 수 있다.  
뿐만 아니라 실행 시간도 단축되었다.

Overlapped IO와 동기식 읽기의 차이는
- Compute time 이 길수록,
- 파일 사이즈가 클수록

더욱 두드러지게 나타난다. 동기식의 경우 다음 ReadFile Call을 보내기까지의 걸리는 시간에 저 두 요인이 작용하기 때문이다.

실제로 평균 파일 사이즈를 10MiB 로 늘렸을 때,

```
945.63ms (Sync) vs 932.64ms (Overlapped IO)
Delta 12.99ms
```
로 더 차이가 벌어진 것을 확인할 수 있다.

또한 Compute time 평균을 4.88ms 로 늘렸을 때에도 측정해 보았는데,

```
131.46ms (Sync) vs 118.83ms (Overlapped IO)
Delta 12.63ms
```

로 차이가 벌어진 것을 확인할 수 있다. 하지만 Compute time 이 상당히 커질 경우 오히려 동기로 읽는 것이 빨라지는 시점이 있는데,

```
222.35ms (Sync) vs 234.46ms (Overlapped IO)
Delta -12.11ms
```

이러한 현상이 일어나는 이유는 ReadFile Task를 담당하는 쓰레드가 일을 마친 후 작업하고 있지 않아,  
Compute 를 할 수 있는 쓰레드 수가 하나 줄기 때문에 이런 일이 발생하는 것이다.

이는 총 쓰레드 개수가 달라지면 변화하는데,
```
189.62ms (5) vs 185.13ms (1/4)    -4.49ms
159.82ms (6) vs 152.16ms (1/5)    +7.65ms
141.92ms (7) vs 128.93ms (1/6)    +12.98ms
133.60ms (8) vs 118.21ms (1/7)    +15.39ms
```
쓰레드 개수가 동일함에도 불구하고, 총 쓰레드 개수가 늘어날수록 Overlapped IO가 더욱 빨라진다.

*결과적으로...*
- 파일 사이즈가 클수록 Overlapped IO가 유리하다.
- Compute time 이 길수록 Overlapped IO가 유리하나, 총 쓰레드 수가 작을 경우 비슷하거나 오히려 나쁠 수 있다. 하지만 총 쓰레드 수가 늘어날수록 Overlapped IO가 유리해진다.