```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
INTEL XEON PLATINUM 8573C 3.00GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method                   | Producers | Mean     | Error     | StdDev   | Op/s        | Gen0   | Allocated |
|------------------------- |---------- |---------:|----------:|---------:|------------:|-------:|----------:|
| **ConcurrentSubmitAndDrain** | **1**         | **435.7 ns** |  **36.48 ns** | **19.08 ns** | **2,295,402.7** | **0.0059** |     **567 B** |
| **ConcurrentSubmitAndDrain** | **4**         | **705.4 ns** | **114.04 ns** | **59.64 ns** | **1,417,724.3** | **0.0078** |     **690 B** |
| **ConcurrentSubmitAndDrain** | **16**        | **677.7 ns** |  **27.74 ns** | **14.51 ns** | **1,475,608.4** | **0.0078** |     **701 B** |
