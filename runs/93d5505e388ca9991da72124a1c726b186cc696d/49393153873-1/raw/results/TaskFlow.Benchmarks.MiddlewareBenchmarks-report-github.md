```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.52GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method             | Layers | Mean     | Error     | StdDev    | Op/s      | Gen0   | Allocated |
|------------------- |------- |---------:|----------:|----------:|----------:|-------:|----------:|
| **PipelineCompletion** | **0**      | **1.223 μs** | **0.0188 μs** | **0.0083 μs** | **817,436.6** | **0.0057** |     **513 B** |
| **PipelineCompletion** | **1**      | **2.053 μs** | **0.3176 μs** | **0.1661 μs** | **487,171.0** | **0.0153** |    **1605 B** |
| **PipelineCompletion** | **2**      | **2.467 μs** | **0.0599 μs** | **0.0313 μs** | **405,318.7** | **0.0229** |    **2110 B** |
| **PipelineCompletion** | **4**      | **2.896 μs** | **0.1652 μs** | **0.0864 μs** | **345,282.6** | **0.0305** |    **3119 B** |
| **PipelineCompletion** | **8**      | **3.739 μs** | **0.0829 μs** | **0.0434 μs** | **267,438.8** | **0.0610** |    **5136 B** |
