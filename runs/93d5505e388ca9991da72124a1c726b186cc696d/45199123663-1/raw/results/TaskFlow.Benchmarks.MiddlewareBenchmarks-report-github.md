```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.21GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method             | Layers | Mean     | Error     | StdDev    | Op/s      | Gen0   | Allocated |
|------------------- |------- |---------:|----------:|----------:|----------:|-------:|----------:|
| **PipelineCompletion** | **0**      | **1.178 μs** | **0.0242 μs** | **0.0127 μs** | **848,711.0** | **0.0057** |     **513 B** |
| **PipelineCompletion** | **1**      | **2.240 μs** | **0.0270 μs** | **0.0141 μs** | **446,402.6** | **0.0191** |    **1605 B** |
| **PipelineCompletion** | **2**      | **2.349 μs** | **0.0448 μs** | **0.0199 μs** | **425,674.9** | **0.0229** |    **2111 B** |
| **PipelineCompletion** | **4**      | **2.835 μs** | **0.1081 μs** | **0.0480 μs** | **352,756.8** | **0.0305** |    **3120 B** |
| **PipelineCompletion** | **8**      | **3.540 μs** | **0.0995 μs** | **0.0521 μs** | **282,500.8** | **0.0610** |    **5136 B** |
