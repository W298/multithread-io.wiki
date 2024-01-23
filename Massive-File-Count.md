## Massive File Count

```
File distribution: IDENTICAL
File size: 4 KiB
File compute time: 0.048828 ms ~ 4.882812 ms, Mean(0.390625 ms), Variance(0.390625 ms)
Total file size: 3.9GiB (100만개)
```

### ReadFile vs ReadFile

```
READFILE (16쓰레드) - 1602226ms (1602초)
READFILE (8/8쓰레드) - 77443ms (77초)
READFILE (12/12쓰레드) - 39592ms (39초)
```

![](img/Massive-File-Count/1.png)  
*<READFILE 16쓰레드 - 1602226ms>*

READFILE 16쓰레드일 때는 총 `1602초`가 걸렸다.  
이전에 테스트한 것과 같이, ReadFile Call이 커널 병목으로 인해 매우 느려지면서 매우 느리게 실행된 결과이다.

특히나 파일 개수가 많아지면서 차이가 굉장히 벌어지는 것을 확인할 수 있다.

### ReadFile vs Memory Mapped File

```
READFILE (8/8쓰레드) - 77443ms (77초)
READFILE (12/12쓰레드) - 39592ms (39초)
MMAP (8쓰레드) - 49619ms (49초)
MMAP (16쓰레드) - 36059ms (36초)
MMAP (24쓰레드) - 31281ms (31초)
MMAP (32쓰레드) - 29456ms (29초)
MMAP (48쓰레드) - 27975ms (27초)
MMAP (64쓰레드) - 29079ms (29초)
```

![](img/Massive-File-Count/2.png)  
![](img/Massive-File-Count/3.png)  
*<MMAP 16쓰레드 - 36059ms>*

Memory Mapped File로 테스트한 결과는 위와 같이 균일한 Task time들을 가졌다.  
ReadFile의 Optimal 조합인 12/12쓰레드로 테스트한 결과보다 더 좋은 결과를 보였다.

쓰레드 개수를 더 늘려 보았더니, 시간을 더 단축할 수 있었다.

이러한 결과가 나온 이유는,

1. 파일의 사이즈가 page size보다 작거나 같기 때문에 page fault 간의 Gap이 없고,
2. 파일의 개수가 매우 많아도 ReadFile Call을 보낼 필요가 없으므로 병목도 생기지 않아 MMAP이 유리한 결과를 보여주는 것으로 해석할 수 있다.

### General File Set

```
File distribution: EXP
File size: 1024 ~ 1048576, Mean(4096), Variance(1048576)
File compute time: 0.048828 ms ~ 4.882812 ms, Mean(0.390625 ms), Variance(0.390625 ms)
Total file size: 3.44GiB (100만개)
```

```
[READFILE]
4/4 쓰레드 - 85946ms
8/8 쓰레드 - 51360ms
12/12 쓰레드 - 39747ms
16/16 쓰레드 - 35883ms
```

```
[MMAP]
8쓰레드 - 54847ms
16쓰레드 - 33253ms
24쓰레드 - 27761ms
32쓰레드 - 28042ms
```