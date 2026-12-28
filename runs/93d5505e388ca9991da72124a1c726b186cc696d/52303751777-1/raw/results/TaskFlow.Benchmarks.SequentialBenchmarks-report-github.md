```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
INTEL XEON PLATINUM 8573C 3.00GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method          | Token               | Mean     | Error     | StdDev    | Op/s      | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|---------------- |-------------------- |---------:|----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **SyncCompletion**  | **None**                | **1.270 μs** | **0.0079 μs** | **0.0041 μs** | **787,704.6** |  **1.00** |    **0.00** | **0.0057** |     **513 B** |        **1.00** |
| AsyncCompletion | None                | 2.206 μs | 0.0725 μs | 0.0379 μs | 453,221.7 |  1.74 |    0.03 | 0.0076 |     712 B |        1.39 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **Live**                | **1.355 μs** | **0.0168 μs** | **0.0088 μs** | **737,755.0** |  **1.00** |    **0.01** | **0.0057** |     **529 B** |        **1.00** |
| AsyncCompletion | Live                | 2.417 μs | 0.0449 μs | 0.0235 μs | 413,700.0 |  1.78 |    0.02 | 0.0076 |     728 B |        1.38 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **CanceledCooperative** | **1.326 μs** | **0.0203 μs** | **0.0090 μs** | **754,039.7** |  **1.00** |    **0.01** | **0.0038** |     **529 B** |        **1.00** |
| AsyncCompletion | CanceledCooperative | 2.367 μs | 0.0358 μs | 0.0187 μs | 422,427.9 |  1.79 |    0.02 | 0.0076 |     728 B |        1.38 |
