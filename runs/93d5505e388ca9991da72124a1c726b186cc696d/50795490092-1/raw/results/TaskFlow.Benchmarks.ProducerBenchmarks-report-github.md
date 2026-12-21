```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.69GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method                   | Producers | Mean     | Error     | StdDev   | Op/s        | Gen0   | Gen1   | Allocated |
|------------------------- |---------- |---------:|----------:|---------:|------------:|-------:|-------:|----------:|
| **ConcurrentSubmitAndDrain** | **1**         | **399.2 ns** |  **11.71 ns** |  **4.18 ns** | **2,504,831.2** | **0.0059** |      **-** |     **538 B** |
| **ConcurrentSubmitAndDrain** | **4**         | **537.3 ns** | **157.73 ns** | **82.50 ns** | **1,861,176.7** | **0.0078** | **0.0039** |     **692 B** |
| **ConcurrentSubmitAndDrain** | **16**        | **506.2 ns** |  **49.63 ns** | **25.96 ns** | **1,975,402.4** | **0.0078** |      **-** |     **696 B** |
