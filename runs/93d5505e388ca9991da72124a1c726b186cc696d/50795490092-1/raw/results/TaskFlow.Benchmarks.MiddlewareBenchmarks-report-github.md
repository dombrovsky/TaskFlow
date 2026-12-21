```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.69GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method             | Layers | Mean     | Error     | StdDev    | Op/s      | Gen0   | Allocated |
|------------------- |------- |---------:|----------:|----------:|----------:|-------:|----------:|
| **PipelineCompletion** | **0**      | **1.230 μs** | **0.0657 μs** | **0.0344 μs** | **813,013.4** | **0.0038** |     **513 B** |
| **PipelineCompletion** | **1**      | **2.243 μs** | **0.0301 μs** | **0.0157 μs** | **445,785.7** | **0.0153** |    **1604 B** |
| **PipelineCompletion** | **2**      | **2.534 μs** | **0.0224 μs** | **0.0117 μs** | **394,566.0** | **0.0229** |    **2110 B** |
| **PipelineCompletion** | **4**      | **2.920 μs** | **0.0346 μs** | **0.0181 μs** | **342,492.9** | **0.0343** |    **3120 B** |
| **PipelineCompletion** | **8**      | **3.776 μs** | **0.1069 μs** | **0.0559 μs** | **264,836.1** | **0.0610** |    **5136 B** |
