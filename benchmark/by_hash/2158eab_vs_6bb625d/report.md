# Benchmark Report

## Summary

**36** benchmarks were executed, **0** showed regressions, and **2** showed improvements.

![Spread of changes](summary.png)

## Job Properties

*Commits:* [JuliaLang/julia@2158eab37f68ee67d2dce809e6745ac96713a47d](https://github.com/JuliaLang/julia/commit/2158eab37f68ee67d2dce809e6745ac96713a47d) vs [JuliaLang/julia@6bb625d7f3156b45aa27aeaa2e98084802b95943](https://github.com/JuliaLang/julia/commit/6bb625d7f3156b45aa27aeaa2e98084802b95943)

*Comparison Diff:* [6bb625d...2158eab](https://github.com/JuliaLang/julia/compare/6bb625d7f3156b45aa27aeaa2e98084802b95943...2158eab37f68ee67d2dce809e6745ac96713a47d)

*Note:* Comparison is against the merge-base of `master` (the common ancestor of the PR branch and `master`), so it reflects only the PR's changes.

*Triggered By:* [link](https://github.com/JuliaLang/julia/pull/65782#issuecomment-7848786511)

*Tag Predicate:* `"inference"`

## Results

*Note: If Chrome is your browser, I strongly recommend installing the [Wide GitHub](https://chrome.google.com/webstore/detail/wide-github/kaalofacklcidaampbokdplbklpeldpj?hl=en)
extension, which makes the result table easier to read.*

Below is a table of this job's results, obtained by running the benchmarks found in
[JuliaCI/BaseBenchmarks.jl](https://github.com/JuliaCI/BaseBenchmarks.jl). The values
listed in the `ID` column have the structure `[parent_group, child_group, ..., key]`,
and can be used to index into the BaseBenchmarks suite to retrieve the corresponding
benchmarks.

The percentages accompanying time and memory values in the below table are noise tolerances. The "true"
time/memory value for a given benchmark is expected to fall within this percentage of the reported value.

A ratio greater than `1.0` denotes a possible regression (marked with :x:), while a ratio less
than `1.0` denotes a possible improvement (marked with :white_check_mark:). Only significant results - results
that indicate possible regressions or improvements - are shown below (thus, an empty table means that all
benchmark results remained invariant between builds).

| ID | time ratio | memory ratio |
|----|------------|--------------|
| `["inference", "optimization", "REPL.REPLCompletions.completions"]` | 0.91 (5%) :white_check_mark: | 1.00 (1%)  |
| `["inference", "optimization", "many_const_calls"]` | 0.91 (5%) :white_check_mark: | 1.00 (1%)  |

## Benchmark Group List

Here's a list of all the benchmark groups executed by this job:

- `["inference", "abstract interpretation"]`
- `["inference", "allinference"]`
- `["inference", "optimization"]`

## Version Info

#### Primary Build

```
Julia Version 1.15.0-DEV.1324
Build Info:
  Commit 2158eab37f (2026-12-17 14:43 UTC)
  GC: Built with stock GC
  Base Sysimage: native (x86_64-linux-gnu)
  Matched Sysimage: native
Platform Info:
  OS: Linux (x86_64-unknown-linux-gnu)
      Ubuntu 22.04.5 LTS
  uname: Linux 5.15.0-208-generic #218-Ubuntu SMP Wed Dec 2 18:48:38 UTC 2026 x86_64 x86_64
  CPU: Intel(R) Xeon(R) CPU E3-1241 v3 @ 3.50GHz (haswell):
              speed         user         nice          sys         idle          irq
       #1  3500 MHz        550 s          0 s         24 s       1882 s          0 s  
       #2  3500 MHz       2010 s          0 s         19 s        465 s          0 s  
       #3  3501 MHz        528 s          0 s         16 s       1951 s          0 s  
       #4  3502 MHz        676 s          0 s         20 s       1798 s          0 s  
       #5  3503 MHz        554 s          0 s         17 s       1924 s          0 s  
       #6  3502 MHz        629 s          0 s         17 s       1842 s          0 s  
       #7  3503 MHz        541 s          0 s         16 s       1937 s          0 s  
       #8  3500 MHz        610 s          0 s         22 s       1862 s          0 s  
  Memory: 31.301 GiB (23.513 GiB free)
  Uptime: 2499.89 sec
  Load Avg:  1.0  1.07  1.8
  WORD_SIZE: 64
  LLVM: libLLVM-23.1.4 (ORCJIT, haswell)
Threads: 1 default, 1 interactive, 1 GC (on 8 virtual cores)

```

#### Comparison Build

```
Julia Version 1.15.0-DEV.1323
Build Info:
  Commit 6bb625d7f3 (2026-12-17 14:20 UTC)
  GC: Built with stock GC
  Base Sysimage: native (x86_64-linux-gnu)
  Matched Sysimage: native
Platform Info:
  OS: Linux (x86_64-unknown-linux-gnu)
      Ubuntu 22.04.5 LTS
  uname: Linux 5.15.0-208-generic #218-Ubuntu SMP Wed Dec 2 18:48:38 UTC 2026 x86_64 x86_64
  CPU: Intel(R) Xeon(R) CPU E3-1241 v3 @ 3.50GHz (haswell):
              speed         user         nice          sys         idle          irq
       #1  3500 MHz        574 s          0 s         38 s       3232 s          0 s  
       #2  3500 MHz       3373 s          0 s         21 s        510 s          0 s  
       #3  3500 MHz        536 s          0 s         16 s       3353 s          0 s  
       #4  3500 MHz        694 s          0 s         21 s       3190 s          0 s  
       #5  3504 MHz        560 s          0 s         17 s       3326 s          0 s  
       #6  3501 MHz        635 s          0 s         18 s       3243 s          0 s  
       #7  3501 MHz        549 s          0 s         17 s       3340 s          0 s  
       #8  3509 MHz        624 s          0 s         22 s       3258 s          0 s  
  Memory: 31.301 GiB (24.143 GiB free)
  Uptime: 3910.93 sec
  Load Avg:  1.04  1.05  1.21
  WORD_SIZE: 64
  LLVM: libLLVM-23.1.4 (ORCJIT, haswell)
Threads: 1 default, 1 interactive, 1 GC (on 8 virtual cores)

```

#### Nanosoldier
Nanosoldier commit: [`a31ca97`](https://github.com/JuliaCI/Nanosoldier.jl/commit/a31ca97d24f0e880a5d3b4ba999344a5fffb696f)
