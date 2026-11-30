```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
AMD EPYC 7763 2.64GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v3
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v3

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method             | Layers | Mean       | Error    | StdDev   | Op/s        | Gen0   | Allocated |
|------------------- |------- |-----------:|---------:|---------:|------------:|-------:|----------:|
| **PipelineCompletion** | **0**      |   **943.7 ns** | **14.14 ns** |  **5.04 ns** | **1,059,685.8** | **0.0305** |     **512 B** |
| **PipelineCompletion** | **1**      | **1,989.4 ns** | **32.71 ns** | **17.11 ns** |   **502,654.1** | **0.0916** |    **1606 B** |
| **PipelineCompletion** | **2**      | **2,256.6 ns** | **47.68 ns** | **24.94 ns** |   **443,149.7** | **0.1259** |    **2111 B** |
| **PipelineCompletion** | **4**      | **2,735.6 ns** | **29.20 ns** | **12.96 ns** |   **365,545.2** | **0.1831** |    **3120 B** |
| **PipelineCompletion** | **8**      | **3,959.2 ns** | **39.55 ns** | **20.68 ns** |   **252,575.0** | **0.3052** |    **5136 B** |
