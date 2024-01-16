![1](https://github.com/W298/MultithreadIOSimulator/assets/25034289/187ea86e-eb79-4e25-8c22-37c28ab34c37)
![2](https://github.com/W298/MultithreadIOSimulator/assets/25034289/8f92b6ef-064b-4371-ada2-76dc7e96f101)

10000개 Bunch / 16쓰레드 (9382.308006 ms)

일단 먼저 문제가 생긴다.
ReadFile Call 을 하는 것보다 파일을 읽는 데에 훨씬 많은 시간이 소비되기 때문에  
위처럼 초반에 바짝 작업을 하고서, 다음 작업들은 읽힐때까지 시간이 걸리기 때문에 쓰레드는 할 일이 없어진다.  
그래서 위와 같이 쓰레드가 놀게 된다.

그러므로 무작정 ReadFile Call 을 쓰레드를 늘려서 작업해 봤자 일정시간 이후 쓰레드가 놀아버린다.
그러면 쓰레드가 안놀게 하기 위한 적정 쓰레드 개수가 존재하지 않을까?  

쓰레드가 너무 필요 이상으로 많으면 context switch overhead 때문에 오히려 느려지고,  
그렇다고 너무 적으면 작업이 밀려 느려진다. 그 적정 값을 찾아야 한다.

![3](https://github.com/W298/MultithreadIOSimulator/assets/25034289/5cf62793-a868-4b18-9f12-6ea17a0be9df)

10000개 Bunch / 4쓰레드 (9377.736092 ms)

쓰레드의 개수를 줄이면 context switch overhead 가 줄어들기 때문에 비슷하거나 약간 더 빨라진 것을 확인할 수 있다.

![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/58985dac-b3a9-4048-a709-6a8b5fb60f88)

10000개 Bunch / 2쓰레드 (9379.302979 ms)

쓰레드 2개로 테스트해 보았는데, 오히려 작업이 밀려 더 오래 걸리는 것을 확인할 수 있다.

![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/fb568cdf-67fd-4a5f-bbb0-aa17b5e6979e)
![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/ed07361f-6c37-4e37-9334-f47cb6444375)

위처럼 실제로 ReadFile Call 작업시간이 늘어졌다.

