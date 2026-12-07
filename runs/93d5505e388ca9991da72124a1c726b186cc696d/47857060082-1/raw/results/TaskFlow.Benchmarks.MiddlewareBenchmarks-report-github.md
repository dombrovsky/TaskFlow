```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 2.70GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method             | Layers | Mean     | Error     | StdDev    | Op/s      | Gen0   | Allocated |
|------------------- |------- |---------:|----------:|----------:|----------:|-------:|----------:|
| **PipelineCompletion** | **0**      | **1.212 μs** | **0.0383 μs** | **0.0200 μs** | **825,125.4** | **0.0057** |     **513 B** |
| **PipelineCompletion** | **1**      | **2.295 μs** | **0.0466 μs** | **0.0207 μs** | **435,637.4** | **0.0153** |    **1605 B** |
| **PipelineCompletion** | **2**      | **2.582 μs** | **0.0832 μs** | **0.0369 μs** | **387,226.5** | **0.0229** |    **2110 B** |
| **PipelineCompletion** | **4**      | **2.938 μs** | **0.0318 μs** | **0.0141 μs** | **340,329.8** | **0.0343** |    **3120 B** |
| **PipelineCompletion** | **8**      | **3.776 μs** | **0.0384 μs** | **0.0170 μs** | **264,855.6** | **0.0610** |    **5136 B** |
