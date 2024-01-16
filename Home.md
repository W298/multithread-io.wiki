![1](https://github.com/W298/MultithreadIOSimulator/assets/25034289/187ea86e-eb79-4e25-8c22-37c28ab34c37)
![2](https://github.com/W298/MultithreadIOSimulator/assets/25034289/8f92b6ef-064b-4371-ada2-76dc7e96f101)

10000개 Bunch / 16쓰레드 (9382.308006 ms)

일단 먼저 문제가 생긴다.
ReadFile Call 을 하는 것보다 파일을 읽는 데에 훨씬 많은 시간이 소비되기 때문에  
위처럼 초반에 바짝 작업을 하고서, 다음 작업들은 읽힐때까지 시간이 걸리기 때문에 쓰레드는 할 일이 없어진다.  
그래서 위와 같이 쓰레드가 놀게 된다.

그러므로 무작정 ReadFile Call 을 쓰레드를 늘려서 작업해 봤자 일정시간 이후 쓰레드가 놀아버린다.
그러면 쓰레드가 안놀게 하기 위한 적정 쓰레드 개수가 존재하지 않을까?  

![3](https://github.com/W298/MultithreadIOSimulator/assets/25034289/5cf62793-a868-4b18-9f12-6ea17a0be9df)

10000개 Bunch / 4쓰레드 (9377.736092 ms)

쓰레드를 4개로 줄여 보았다. context switch overhead 가 줄어들기 때문에 비슷하거나 약간 더 빨라진 것을 확인할 수 있다.

![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/58985dac-b3a9-4048-a709-6a8b5fb60f88)

10000개 Bunch / 2쓰레드 (9379.302979 ms)

![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/f7832d51-5afe-47c5-9832-ebfa460afd1c)

10000깨 Bunch / 1쓰레드 (9377.556801 ms)

쓰레드 1개로 하는 것이 모든 테스트에서 16쓰레드로 하는 것보다 더 좋은 결과가 나왔다!

![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/fb568cdf-67fd-4a5f-bbb0-aa17b5e6979e)
![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/ed07361f-6c37-4e37-9334-f47cb6444375)
![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/358d0334-f60d-4c0e-bf5b-bac576710eea)

위처럼 실제로 ReadFile Call 이 끝나는 시간이 늦어진 것은 확실하다.  
하지만 아무리 ReadFile Call 이 빨라졌다고 해도, 디스크는 한번에 하나만 읽을 수 있기 때문에  
Disk Queue 에 쌓인 데이터가 있는 이상, 얼마나 빠르게 ReadFile Call 이 완료되든 간에 의미가 없는 것이다.

만일 파일을 읽는 데에 걸리는 시간이 ReadFile Call 처리 속도보다 빠를 경우, Disk 가 놀게 될 것이다.  
하지만 대개 ReadFile Call 은 0.3ms 전후로 처리된다.

이러한 효과는 파일 크기가 클수록, 디스크 읽기 속도가 느릴수록 더 잘 드러나게 된다.