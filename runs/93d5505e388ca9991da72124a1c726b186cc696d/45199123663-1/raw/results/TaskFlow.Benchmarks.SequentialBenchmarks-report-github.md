```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
Intel Xeon 6975P-C 3.21GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method          | Token               | Mean     | Error     | StdDev    | Op/s      | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|---------------- |-------------------- |---------:|----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
| **SyncCompletion**  | **None**                | **1.206 μs** | **0.0207 μs** | **0.0108 μs** | **829,217.7** |  **1.00** |    **0.01** | **0.0038** |     **513 B** |        **1.00** |
| AsyncCompletion | None                | 2.010 μs | 0.0837 μs | 0.0438 μs | 497,396.7 |  1.67 |    0.04 | 0.0076 |     712 B |        1.39 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **Live**                | **1.192 μs** | **0.0426 μs** | **0.0189 μs** | **839,242.9** |  **1.00** |    **0.02** | **0.0038** |     **529 B** |        **1.00** |
| AsyncCompletion | Live                | 1.955 μs | 0.1515 μs | 0.0792 μs | 511,476.3 |  1.64 |    0.07 | 0.0076 |     728 B |        1.38 |
|                 |                     |          |           |           |           |       |         |        |           |             |
| **SyncCompletion**  | **CanceledCooperative** | **1.192 μs** | **0.0283 μs** | **0.0148 μs** | **838,873.1** |  **1.00** |    **0.02** | **0.0038** |     **528 B** |        **1.00** |
| AsyncCompletion | CanceledCooperative | 2.114 μs | 0.0226 μs | 0.0118 μs | 473,003.5 |  1.77 |    0.02 | 0.0076 |     728 B |        1.38 |
