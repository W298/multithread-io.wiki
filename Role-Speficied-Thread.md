## Role Speficied Thread

> [!NOTE]
> Read Call Time을 최소화하면서도 Waiting 시간이 거의 없는 쓰레드 개수만큼을 Read Call Task Role로 할당하고,  
> Compute time 과 파일 개수를 고려하여 Compute Task가 밀리지 않을 만큼의 쓰레드를 Compute Task Role로 할당하면 최적의 결과를 얻을 수 있다.

```
File distribution: EXP
File size: 1024 ~ 1048576, Mean(4096), Variance(1048576)
File compute time: 0.048828 ms ~ 4.882812 ms, Mean(0.390625 ms), Variance(0.390625 ms)
Total file size: 33.332114 MiB (1만개)
```

결국 Read Call Task를 빠르게 처리하는 데에는 한계에 부딪혔다. 그러면 결국 남은 것은 Compute Time 이다.  
파일 사이즈가 큰 경우 Compute Time 이 큰 의미를 갖지는 못했으나, 파일 사이즈가 현재 상당히 작고 많기 때문에 Compute Time 이 중요하게 작용한다.

그러면 Read Call Time을 최소화하면서도 Waiting 시간이 거의 없는 쓰레드 개수만큼을 Read Call Task Role로 할당하고,  
나머지 쓰레드는 전부 Compute Task Role로 설정하면 더 좋은 결과를 얻을 수 있지 않을까?

```
            Read Call Ends  Waiting   Elapsed time
32 Thread - 434ms           (49%)     527ms
24 Thread - 420ms           (36%)     524ms
16 Thread - 438ms           (22%)     602ms
15 Thread - 443ms           (19%)     622ms
14 Thread - 451ms           (16%)     675ms
12 Thread - 461ms           (12%)     736ms
08 Thread - 525ms           (6%)      1018ms
```

12 ~ 14쓰레드일 때가 Waiting 비율이 높지 않으면서 적절한 실행시간을 가진다.

```
(RnC) 12 Thread (C) 20 Thread - 430ms    (10%)    471ms
(Rnc) 12 Thread (C) 16 Thread - 412ms    (10%)    450ms
(Rnc) 12 Thread (C) 12 Thread - 414ms    (10%)    439ms
(Rnc) 08 Thread (C) 12 Thread - 455ms    (6%)     472ms

RnC = 기존 방식 (Read and Compute)  
C = Compute 만 하는 쓰레드
```

Read Call Task가 끝나는 시간이 느려졌지만, 그만큼 Read Call이 전체적으로 잘 분포되었다는 것으로 병목 현상이 어느정도 해결되었음을 알 수 있다.

![](img/Role-Speficied-Thread/1.png)  
![](img/Role-Speficied-Thread/2.png)  
![](img/Role-Speficied-Thread/3.png)  
*<24쓰레드 (RnC)>*

<br /><br />

![](img/Role-Speficied-Thread/4.png)  
![](img/Role-Speficied-Thread/5.png)  
![](img/Role-Speficied-Thread/6.png)  
*<12 (Rnc) / 12(C) 쓰레드>*

여러번 테스트를 진행해 보았는데, 12/12 가 가장 좋은 결과를 보였다.  
총 시간동안 ReadFile Call이 적절히 분포되어 있어, 한번에 모든 Call을 보내는 것보다 Waiting 시간이 적어 유리하다.  
CPU 사용률 또한 그냥 24쓰레드로 진행했을 때보다 더 좋은 결과를 보여주었다.

이는 파일 구조, 사이즈, Compute Time 에 따라서 다른 결과를 보여줄 것이다.