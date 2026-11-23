```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.21GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method                   | Producers | Mean     | Error    | StdDev   | Op/s        | Gen0   | Gen1   | Allocated |
|------------------------- |---------- |---------:|---------:|---------:|------------:|-------:|-------:|----------:|
| **ConcurrentSubmitAndDrain** | **1**         | **412.2 ns** | **14.58 ns** |  **6.47 ns** | **2,425,947.6** | **0.0059** |      **-** |     **538 B** |
| **ConcurrentSubmitAndDrain** | **4**         | **483.5 ns** | **25.87 ns** | **13.53 ns** | **2,068,191.2** | **0.0083** | **0.0049** |     **685 B** |
| **ConcurrentSubmitAndDrain** | **16**        | **486.1 ns** | **32.61 ns** | **11.63 ns** | **2,057,045.2** | **0.0078** |      **-** |     **695 B** |
