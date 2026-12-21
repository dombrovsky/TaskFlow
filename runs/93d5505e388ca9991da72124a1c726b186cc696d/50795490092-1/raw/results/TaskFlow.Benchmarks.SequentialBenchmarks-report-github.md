```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.69GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method          | Token               | Mean     | Error     | StdDev    | Op/s      | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|---------------- |-------------------- |---------:|----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **SyncCompletion**  | **None**                | **1.269 μs** | **0.0321 μs** | **0.0168 μs** | **787,907.5** |  **1.00** |    **0.02** | **0.0038** |     **513 B** |        **1.00** |
| AsyncCompletion | None                | 2.058 μs | 0.0900 μs | 0.0471 μs | 486,004.1 |  1.62 |    0.04 | 0.0076 |     712 B |        1.39 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **Live**                | **1.218 μs** | **0.0086 μs** | **0.0045 μs** | **820,717.8** |  **1.00** |    **0.00** | **0.0038** |     **529 B** |        **1.00** |
| AsyncCompletion | Live                | 2.086 μs | 0.0856 μs | 0.0448 μs | 479,313.3 |  1.71 |    0.04 | 0.0076 |     728 B |        1.38 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **CanceledCooperative** | **1.232 μs** | **0.0173 μs** | **0.0090 μs** | **811,454.2** |  **1.00** |    **0.01** | **0.0038** |     **529 B** |        **1.00** |
| AsyncCompletion | CanceledCooperative | 2.076 μs | 0.0150 μs | 0.0078 μs | 481,676.6 |  1.68 |    0.01 | 0.0076 |     728 B |        1.38 |
