## Overlapped IO Performance

> [!NOTE]
> Overlapped IO를 사용하여 여러 파일을 겹쳐 Read를 수행해도 결국 거의 Read 자체 성능은 동일한 성능을 가진다.  
> Overlapped IO 를 사용하면, Read Call Task의 실행시간에 영향을 받지 않고서 작업이 가능한 이점이 있다.  
> 하지만 Computing 하는 작업은 결국 읽기가 끝나야 가능하기 때문에 이는 Overlapped IO의 이점을 살릴 수 없다.

![](img/draw.png)

![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/a9ee8f7e-e575-4fab-9515-835175dcfed4)
<img src="https://github.com/W298/MultithreadIOSimulator/assets/25034289/b2fb822a-8612-423e-ac61-92f57254cb43" width="500px" />  
*<512MB 40개, 20GiB (전체 Read 38461ms)>*

위는 40개의 IO 요청이 겹친 예시이다.

파일들이 겹쳐서 처리되기 때문에 파일 하나만 처리하는 것보다 더 큰 Latency 를 보여준다.  
위처럼 겹치는 파일이 점점 많아질수록 Latency가 일정 수치만큼 계속 증가하는 것을 확인할 수 있다.

![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/c5614130-64ab-4589-afd8-bb17130d401b)
![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/aff60d15-391e-47d7-ba0a-6aa26a806b9e)  
*<512MB 40개, 20GiB (전체 Read 40364ms)>*

위는 40개의 IO 요청을 겹치지 않게 구성한 테스트이다.  
겹쳐서 처리되지 않기 때문에 512MB 파일 1개만 Read 하는 데에 걸린 시간이 `961.72ms` 로 짧아졌다.

![image](https://github.com/W298/MultithreadIOSimulator/assets/25034289/aa0e7e9b-31ba-48b1-a606-09bfa375e66a)  
*<512MB 40개, 20GiB (전체 Read 40364ms)>*

Overlapped IO가 더 빠른 성능을 보여주나, 이는 위와 같이 Read Call Task가 `55ms` 정도 걸려 실제 디스크 작업이 끊겨 생기는 오차로, 엄밀하게 Read 속도만 고려한다면 `40364ms - 55ms * 40 = 38164ms` 로 비슷한 결과를 보인다.

Overlapped IO를 사용하여 여러 파일을 겹쳐 Read를 수행해도 결국 거의 Read 자체 성능은 동일한 성능을 가진다.  
하지만 Overlapped IO 를 사용하면, Read Call Task의 실행시간에 영향을 받지 않고서 작업이 가능한 이점이 있다.

하지만 읽은 파일을 Computing 하는 작업은 결국 읽기가 끝나야 가능하기 때문에  
결론적으로 이는 Overlapped IO의 이점을 살릴 수 없다.

Overlapped IO 를 사용하여 여러 파일을 겹쳐 읽었을 때의 걸린 시간을 이용하여 읽기 속도를 계산해 보면,  
`20 * 1024 MiB / 38.461s = 532 MiB/s` 로 현재 SSD 최대 속도와 근접한 모습을 보인다.

<br /><br /><br />