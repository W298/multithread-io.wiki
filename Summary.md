## Summary

![](img/Summary/1.png)  
![](img/Summary/2.png)  

### File Size

- 파일 사이즈가 page size 보다 작은 경우, Memory Mapped File을 사용하는 것이 최적이다.
- 디스크 큐가 비어있지 않을 만큼 CreateFile / ReadFile Call을 빠르게 보내주어야 한다.

    - 파일이 너무 빨리 처리되어 디스크 큐가 자꾸 빈다면, Read Call 쓰레드의 개수를 늘려야 한다.
    - Compute 쓰레드는 Compute Time이 길수록, 파일 개수가 많을수록 이에 비례하여 할당하면 된다.

- 파일 사이즈가 커서 디스크는 일하지만 CPU가 노는 경우, 쓰레드의 개수를 줄이거나 작업을 끊어 처리함으로써 자원을 절약하는 방법을 사용해야 한다.

    - 이 경우 실행시간을 단축하는 것은 불가능하다.

### File Count

- 파일 사이즈가 page size 보다 작고, 개수가 매우 많은 경우 Memory Mapped File을 사용하고, 가능한 한 많은 쓰레드를 할당해 주는 것이 유리하다.
- ReadFile Call을 한번에 많이 몰아서 보내는 것보다, 전체 실행시간에 분포되도록 해야 한다.