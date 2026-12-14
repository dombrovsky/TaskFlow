```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.52GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method                   | Producers | Mean     | Error    | StdDev   | Op/s        | Gen0   | Allocated |
|------------------------- |---------- |---------:|---------:|---------:|------------:|-------:|----------:|
| **ConcurrentSubmitAndDrain** | **1**         | **385.7 ns** |  **3.56 ns** |  **1.27 ns** | **2,592,480.4** | **0.0059** |     **547 B** |
| **ConcurrentSubmitAndDrain** | **4**         | **503.5 ns** | **31.71 ns** | **14.08 ns** | **1,986,031.2** | **0.0078** |     **689 B** |
| **ConcurrentSubmitAndDrain** | **16**        | **491.8 ns** | **34.44 ns** | **15.29 ns** | **2,033,229.3** | **0.0078** |     **702 B** |
