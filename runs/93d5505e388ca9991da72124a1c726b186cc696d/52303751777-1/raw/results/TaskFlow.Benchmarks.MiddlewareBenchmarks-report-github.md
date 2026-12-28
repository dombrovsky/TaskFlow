```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
INTEL XEON PLATINUM 8573C 3.00GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method             | Layers | Mean     | Error     | StdDev    | Op/s      | Gen0   | Allocated |
|------------------- |------- |---------:|----------:|----------:|----------:|-------:|----------:|
| **PipelineCompletion** | **0**      | **1.246 μs** | **0.0071 μs** | **0.0031 μs** | **802,726.3** | **0.0057** |     **513 B** |
| **PipelineCompletion** | **1**      | **2.545 μs** | **0.0115 μs** | **0.0051 μs** | **392,919.7** | **0.0191** |    **1605 B** |
| **PipelineCompletion** | **2**      | **2.860 μs** | **0.0150 μs** | **0.0078 μs** | **349,659.0** | **0.0229** |    **2110 B** |
| **PipelineCompletion** | **4**      | **3.416 μs** | **0.0337 μs** | **0.0176 μs** | **292,719.9** | **0.0343** |    **3120 B** |
| **PipelineCompletion** | **8**      | **4.593 μs** | **0.2112 μs** | **0.1105 μs** | **217,707.5** | **0.0610** |    **5136 B** |
