```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 2.70GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method          | Token               | Mean     | Error     | StdDev    | Op/s      | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|---------------- |-------------------- |---------:|----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **SyncCompletion**  | **None**                | **1.256 μs** | **0.0223 μs** | **0.0117 μs** | **796,477.2** |  **1.00** |    **0.01** | **0.0038** |     **513 B** |        **1.00** |
| AsyncCompletion | None                | 2.072 μs | 0.0689 μs | 0.0306 μs | 482,648.4 |  1.65 |    0.03 | 0.0076 |     712 B |        1.39 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **Live**                | **1.229 μs** | **0.0091 μs** | **0.0040 μs** | **813,965.8** |  **1.00** |    **0.00** | **0.0057** |     **529 B** |        **1.00** |
| AsyncCompletion | Live                | 2.095 μs | 0.0475 μs | 0.0249 μs | 477,305.9 |  1.71 |    0.02 | 0.0076 |     728 B |        1.38 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **CanceledCooperative** | **1.242 μs** | **0.0130 μs** | **0.0068 μs** | **804,991.6** |  **1.00** |    **0.01** | **0.0038** |     **529 B** |        **1.00** |
| AsyncCompletion | CanceledCooperative | 2.047 μs | 0.0818 μs | 0.0428 μs | 488,456.9 |  1.65 |    0.03 | 0.0076 |     728 B |        1.38 |
