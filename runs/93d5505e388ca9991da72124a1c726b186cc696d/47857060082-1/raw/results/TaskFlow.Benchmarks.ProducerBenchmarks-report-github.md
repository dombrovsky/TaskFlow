```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 2.70GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method                   | Producers | Mean     | Error    | StdDev   | Op/s        | Gen0   | Gen1   | Allocated |
|------------------------- |---------- |---------:|---------:|---------:|------------:|-------:|-------:|----------:|
| **ConcurrentSubmitAndDrain** | **1**         | **425.3 ns** | **51.50 ns** | **26.94 ns** | **2,351,332.9** | **0.0063** | **0.0010** |     **535 B** |
| **ConcurrentSubmitAndDrain** | **4**         | **498.7 ns** | **12.19 ns** |  **5.41 ns** | **2,005,036.3** | **0.0078** | **0.0039** |     **682 B** |
| **ConcurrentSubmitAndDrain** | **16**        | **546.3 ns** | **77.66 ns** | **34.48 ns** | **1,830,601.9** | **0.0078** |      **-** |     **694 B** |
