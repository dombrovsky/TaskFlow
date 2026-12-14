```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.52GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method          | Token               | Mean     | Error     | StdDev    | Op/s      | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|---------------- |-------------------- |---------:|----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **SyncCompletion**  | **None**                | **1.243 μs** | **0.0070 μs** | **0.0031 μs** | **804,525.0** |  **1.00** |    **0.00** | **0.0038** |     **512 B** |        **1.00** |
| AsyncCompletion | None                | 2.168 μs | 0.0282 μs | 0.0147 μs | 461,348.2 |  1.74 |    0.01 | 0.0076 |     712 B |        1.39 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **Live**                | **1.194 μs** | **0.0373 μs** | **0.0195 μs** | **837,755.6** |  **1.00** |    **0.02** | **0.0057** |     **529 B** |        **1.00** |
| AsyncCompletion | Live                | 2.141 μs | 0.0210 μs | 0.0093 μs | 467,078.9 |  1.79 |    0.03 | 0.0076 |     728 B |        1.38 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **CanceledCooperative** | **1.204 μs** | **0.0200 μs** | **0.0104 μs** | **830,660.0** |  **1.00** |    **0.01** | **0.0038** |     **529 B** |        **1.00** |
| AsyncCompletion | CanceledCooperative | 2.093 μs | 0.0778 μs | 0.0407 μs | 477,817.2 |  1.74 |    0.03 | 0.0076 |     728 B |        1.38 |
