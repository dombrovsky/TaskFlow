```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.5 LTS (Noble Numbat)
INTEL XEON PLATINUM 8573C 3.00GHz, 1 CPU, 4 logical and 2 physical cores
.NET SDK 10.0.100
  [Host]     : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4
  Job-YZJABG : .NET 10.0.0 (10.0.0, 10.0.25.52411), X64 RyuJIT x86-64-v4

IterationCount=8  LaunchCount=1  WarmupCount=3  

```
| Method         | Mean     | Error   | StdDev  | Op/s        | Gen0   | Allocated |
|--------------- |---------:|--------:|--------:|------------:|-------:|----------:|
| SubmitAndDrain | 541.2 ns | 4.37 ns | 1.94 ns | 1,847,781.8 | 0.0059 |     627 B |
