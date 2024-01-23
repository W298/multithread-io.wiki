## How to use?
In `main.cpp`,

modify `FileGenerationArgs` to generate dummy files,  
modify `TestArgument` to run simulation.

- [[Code Description]]

## Table of contents
1. Performance Evaluation
    - [[Overlapped IO Performance]]
    - [[Read Call Task Overhead]]

2. Compare Thread / Task Scheduling
    - [[Multithread Sync vs Overlapped IO]]
    - Overlapped IO
        - [[Do Read Call Task as soon as possible]]
        - [[Role Speficied Thread]]
    - [[Memory Mapped File]]
3. Stress test
    - [[Massive File Count]]
4. [[Summary]]