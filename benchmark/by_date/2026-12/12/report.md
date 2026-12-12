# Benchmark Report

## Summary

**4823** benchmarks were executed, **709** showed regressions, and **183** showed improvements.

![Spread of changes](summary.png)

## Job Properties

*Commit:* [JuliaLang/julia@8c18ddbe4c44a930b72544cc77d84d1d16f9361d](https://github.com/JuliaLang/julia/commit/8c18ddbe4c44a930b72544cc77d84d1d16f9361d)

*Comparison Range:* [3b39da1...8c18ddb](https://github.com/JuliaLang/julia/compare/3b39da13ee5a7e13f6a253640da9ea7117ffee61...8c18ddbe4c44a930b72544cc77d84d1d16f9361d)

*Triggered By:* [link](https://github.com/JuliaLang/julia/commit/8c18ddbe4c44a930b72544cc77d84d1d16f9361d#commitcomment-214866402)

*Tag Predicate:* `ALL`

*Daily Job:* 2026-12-12 vs [2026-12-11](../../2026-12/11/report.md)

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
| `["alloc", "grow_array"]` | 1.00 (5%)  | 1.01 (1%) :x: |
| `["array", "accumulate", ("accumulate", "Float64")]` | 0.94 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["array", "accumulate", ("accumulate", "Int")]` | 0.56 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["array", "accumulate", ("cumsum", "Float64")]` | 0.96 (5%)  | 1.02 (1%) :x: |
| `["array", "accumulate", ("cumsum", "Float64", "dim1")]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["array", "accumulate", ("cumsum", "Float64", "dim2")]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["array", "accumulate", ("cumsum", "Int")]` | 0.55 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["array", "bool", "boolarray_bool_load!"]` | 0.95 (5%) :white_check_mark: | 1.00 (1%)  |
| `["array", "bool", "boolarray_true_fill!"]` | 0.88 (5%) :white_check_mark: | 1.00 (1%)  |
| `["array", "cat", "4467"]` | 1.06 (5%) :x: | 1.00 (1%)  |
| `["array", "cat", ("catnd", 500)]` | 1.00 (5%)  | 1.01 (1%) :x: |
| `["array", "cat", ("catnd_setind", 500)]` | 1.01 (5%)  | 1.01 (1%) :x: |
| `["array", "cat", ("hcat", 500)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["array", "cat", ("hcat_setind", 500)]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["array", "cat", ("hvcat", 500)]` | 1.02 (5%)  | 1.02 (1%) :x: |
| `["array", "cat", ("hvcat_setind", 500)]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["array", "cat", ("vcat", 500)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["array", "cat", ("vcat_setind", 500)]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["array", "comprehension", ("collect", "StepRangeLen{Float64, Base.TwicePrecision{Float64}, Base.TwicePrecision{Float64}, Int64}")]` | 1.54 (5%) :x: | 1.05 (1%) :x: |
| `["array", "comprehension", ("collect", "Vector{Float64}")]` | 1.45 (5%) :x: | 1.05 (1%) :x: |
| `["array", "comprehension", ("comprehension_collect", "StepRangeLen{Float64, Base.TwicePrecision{Float64}, Base.TwicePrecision{Float64}, Int64}")]` | 1.54 (5%) :x: | 1.05 (1%) :x: |
| `["array", "comprehension", ("comprehension_collect", "Vector{Float64}")]` | 1.25 (5%) :x: | 1.05 (1%) :x: |
| `["array", "comprehension", ("comprehension_indexing", "StepRangeLen{Float64, Base.TwicePrecision{Float64}, Base.TwicePrecision{Float64}, Int64}")]` | 1.05 (30%)  | 1.05 (1%) :x: |
| `["array", "comprehension", ("comprehension_indexing", "Vector{Float64}")]` | 1.07 (30%)  | 1.05 (1%) :x: |
| `["array", "comprehension", ("comprehension_iteration", "StepRangeLen{Float64, Base.TwicePrecision{Float64}, Base.TwicePrecision{Float64}, Int64}")]` | 1.05 (5%) :x: | 1.05 (1%) :x: |
| `["array", "comprehension", ("comprehension_iteration", "Vector{Float64}")]` | 1.08 (5%) :x: | 1.05 (1%) :x: |
| `["array", "equality", ("==", "Vector{Int16} == Vector{Int16}")]` | 1.10 (5%) :x: | 1.00 (1%)  |
| `["array", "growth", ("append!", 2048)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["array", "growth", ("append!", 256)]` | 0.61 (5%) :white_check_mark: | 1.01 (1%) :x: |
| `["array", "growth", ("append!", 8)]` | 0.90 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["array", "growth", ("prerend!", 2048)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["array", "growth", ("prerend!", 256)]` | 0.96 (5%)  | 1.03 (1%) :x: |
| `["array", "growth", ("prerend!", 8)]` | 0.86 (5%) :white_check_mark: | 1.06 (1%) :x: |
| `["array", "growth", ("push_multiple!", 2048)]` | 0.87 (5%) :white_check_mark: | 1.14 (1%) :x: |
| `["array", "growth", ("push_multiple!", 256)]` | 0.93 (5%) :white_check_mark: | 1.08 (1%) :x: |
| `["array", "growth", ("push_multiple!", 8)]` | 0.95 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["array", "growth", ("push_single!", 2048)]` | 0.94 (5%) :white_check_mark: | 1.14 (1%) :x: |
| `["array", "growth", ("push_single!", 256)]` | 0.92 (5%) :white_check_mark: | 1.06 (1%) :x: |
| `["array", "growth", ("push_single!", 8)]` | 0.93 (5%) :white_check_mark: | 1.12 (1%) :x: |
| `["array", "index", ("sumcolon", "1.0:0.00010001000100010001:2.0")]` | 0.99 (50%)  | 1.02 (1%) :x: |
| `["array", "index", ("sumcolon", "1.0:1.0:100000.0")]` | 1.00 (50%)  | 1.06 (1%) :x: |
| `["array", "index", ("sumcolon", "100000:-1:1")]` | 0.52 (50%)  | 1.06 (1%) :x: |
| `["array", "index", ("sumcolon", "1:100000")]` | 0.42 (50%) :white_check_mark: | 1.06 (1%) :x: |
| `["array", "index", ("sumcolon", "Base.ReinterpretArray{BaseBenchmarks.ArrayBenchmarks.PairVals{Float32}, 2, Float64, Matrix{Float64}, false}")]` | 0.85 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumcolon", "Base.ReinterpretArray{BaseBenchmarks.ArrayBenchmarks.PairVals{Int32}, 2, Int64, Matrix{Int64}, false}")]` | 0.83 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumcolon", "Matrix{Float64}")]` | 0.84 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumcolon", "Matrix{Int64}")]` | 0.82 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumlogical", "1.0:0.00010001000100010001:2.0")]` | 1.00 (50%)  | 1.02 (1%) :x: |
| `["array", "index", ("sumlogical", "1.0:1.0:100000.0")]` | 1.02 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumlogical", "100000:-1:1")]` | 1.01 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumlogical", "1:100000")]` | 0.94 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumlogical_view", "1.0:0.00010001000100010001:2.0")]` | 0.92 (50%)  | 1.02 (1%) :x: |
| `["array", "index", ("sumlogical_view", "1.0:1.0:100000.0")]` | 0.93 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumlogical_view", "100000:-1:1")]` | 0.93 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumlogical_view", "1:100000")]` | 0.92 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumrange", "1.0:0.00010001000100010001:2.0")]` | 0.99 (50%)  | 1.02 (1%) :x: |
| `["array", "index", ("sumrange", "1.0:1.0:100000.0")]` | 1.01 (50%)  | 1.06 (1%) :x: |
| `["array", "index", ("sumrange", "100000:-1:1")]` | 0.51 (50%)  | 1.06 (1%) :x: |
| `["array", "index", ("sumrange", "1:100000")]` | 0.42 (50%) :white_check_mark: | 1.06 (1%) :x: |
| `["array", "index", ("sumrange", "Base.ReinterpretArray{BaseBenchmarks.ArrayBenchmarks.PairVals{Float32}, 2, Float64, Matrix{Float64}, false}")]` | 0.86 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumrange", "Base.ReinterpretArray{BaseBenchmarks.ArrayBenchmarks.PairVals{Int32}, 2, Int64, Matrix{Int64}, false}")]` | 0.87 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumrange", "Matrix{Float64}")]` | 0.85 (50%)  | 1.01 (1%) :x: |
| `["array", "index", ("sumrange", "Matrix{Int64}")]` | 0.82 (50%)  | 1.01 (1%) :x: |
| `["array", "subarray", ("lucompletepivCopy!", 100)]` | 0.99 (5%)  | 1.08 (1%) :x: |
| `["array", "subarray", ("lucompletepivCopy!", 1000)]` | 0.97 (5%)  | 1.03 (1%) :x: |
| `["array", "subarray", ("lucompletepivCopy!", 250)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["array", "subarray", ("lucompletepivCopy!", 500)]` | 1.01 (5%)  | 1.03 (1%) :x: |
| `["array", "subarray", ("lucompletepivSub!", 100)]` | 0.98 (5%)  | 1.08 (1%) :x: |
| `["array", "subarray", ("lucompletepivSub!", 1000)]` | 1.02 (5%)  | 1.03 (1%) :x: |
| `["array", "subarray", ("lucompletepivSub!", 250)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["array", "subarray", ("lucompletepivSub!", 500)]` | 1.04 (5%)  | 1.03 (1%) :x: |
| `["broadcast", "mix_scalar_tuple", (10, "scal_tup")]` | 1.46 (5%) :x: | 1.00 (1%)  |
| `["broadcast", "sparse", ("(1000, 1000)", 1)]` | 1.12 (5%) :x: | 1.02 (1%) :x: |
| `["broadcast", "sparse", ("(1000, 1000)", 2)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["broadcast", "sparse", ("(10000000,)", 1)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["broadcast", "sparse", ("(10000000,)", 2)]` | 1.03 (5%)  | 1.02 (1%) :x: |
| `["collection", "deletion", ("Vector", "Any", "filter!")]` | 0.96 (25%)  | 1.05 (1%) :x: |
| `["collection", "deletion", ("Vector", "Any", "filter")]` | 0.89 (25%)  | 1.03 (1%) :x: |
| `["collection", "deletion", ("Vector", "Int", "filter!")]` | 0.78 (25%)  | 1.03 (1%) :x: |
| `["collection", "deletion", ("Vector", "Int", "filter")]` | 0.66 (25%) :white_check_mark: | 1.03 (1%) :x: |
| `["collection", "deletion", ("Vector", "String", "filter!")]` | 0.97 (25%)  | 1.12 (1%) :x: |
| `["collection", "deletion", ("Vector", "String", "filter")]` | 0.90 (25%)  | 1.06 (1%) :x: |
| `["collection", "initialization", ("Vector", "Any", "iterator")]` | 0.84 (25%)  | 1.02 (1%) :x: |
| `["collection", "initialization", ("Vector", "Any", "loop")]` | 0.88 (25%)  | 1.13 (1%) :x: |
| `["collection", "initialization", ("Vector", "Any", "loop", "sizehint!")]` | 0.96 (25%)  | 1.02 (1%) :x: |
| `["collection", "initialization", ("Vector", "Int", "iterator")]` | 0.56 (25%) :white_check_mark: | 1.02 (1%) :x: |
| `["collection", "initialization", ("Vector", "Int", "loop")]` | 0.79 (25%)  | 1.13 (1%) :x: |
| `["collection", "initialization", ("Vector", "Int", "loop", "sizehint!")]` | 0.94 (25%)  | 1.02 (1%) :x: |
| `["collection", "initialization", ("Vector", "String", "iterator")]` | 0.84 (25%)  | 1.02 (1%) :x: |
| `["collection", "initialization", ("Vector", "String", "loop")]` | 0.88 (25%)  | 1.13 (1%) :x: |
| `["collection", "initialization", ("Vector", "String", "loop", "sizehint!")]` | 0.97 (25%)  | 1.02 (1%) :x: |
| `["collection", "optimizations", ("IdDict", "abstract", "Bool")]` | 0.97 (25%)  | 1.12 (1%) :x: |
| `["collection", "optimizations", ("IdDict", "abstract", "Int8")]` | 1.00 (25%)  | 1.12 (1%) :x: |
| `["collection", "optimizations", ("IdDict", "abstract", "Nothing")]` | 1.00 (25%)  | 1.12 (1%) :x: |
| `["collection", "optimizations", ("IdDict", "abstract", "UInt16")]` | 1.03 (25%)  | 1.05 (1%) :x: |
| `["collection", "optimizations", ("IdDict", "concrete", "Bool")]` | 0.97 (25%)  | 1.12 (1%) :x: |
| `["collection", "optimizations", ("IdDict", "concrete", "Int8")]` | 1.01 (25%)  | 1.12 (1%) :x: |
| `["collection", "optimizations", ("IdDict", "concrete", "Nothing")]` | 1.02 (25%)  | 1.12 (1%) :x: |
| `["collection", "optimizations", ("IdDict", "concrete", "UInt16")]` | 1.03 (25%)  | 1.05 (1%) :x: |
| `["collection", "queries & updates", ("BitSet", "Int", "length")]` | 1.45 (25%) :x: | 1.00 (1%)  |
| `["collection", "queries & updates", ("Vector", "Any", "push!")]` | 0.93 (25%)  | 1.08 (1%) :x: |
| `["collection", "queries & updates", ("Vector", "Int", "push!")]` | 0.86 (25%)  | 1.11 (1%) :x: |
| `["collection", "queries & updates", ("Vector", "String", "push!")]` | 0.92 (25%)  | 1.11 (1%) :x: |
| `["collection", "set operations", ("BitSet", "Int", "symdiff!", "big")]` | 0.39 (25%) :white_check_mark: | 1.25 (1%) :x: |
| `["collection", "set operations", ("BitSet", "Int", "symdiff!", "small")]` | 0.38 (25%) :white_check_mark: | 1.25 (1%) :x: |
| `["collection", "set operations", ("BitSet", "Int", "union!", "big")]` | 0.39 (25%) :white_check_mark: | 1.25 (1%) :x: |
| `["collection", "set operations", ("BitSet", "Int", "union!", "small")]` | 0.39 (25%) :white_check_mark: | 1.25 (1%) :x: |
| `["collection", "set operations", ("Set", "Int", "intersect")]` | 0.58 (25%) :white_check_mark: | 1.00 (1%)  |
| `["collection", "set operations", ("Set", "Int", "setdiff", "BitSet")]` | 0.65 (25%) :white_check_mark: | 1.00 (1%)  |
| `["collection", "set operations", ("Set", "Int", "setdiff", "Set")]` | 0.64 (25%) :white_check_mark: | 1.00 (1%)  |
| `["collection", "set operations", ("Set", "Int", "setdiff", "Vector")]` | 0.62 (25%) :white_check_mark: | 1.00 (1%)  |
| `["collection", "set operations", ("Set", "Int", "symdiff")]` | 0.58 (25%) :white_check_mark: | 1.00 (1%)  |
| `["collection", "set operations", ("Set", "Int", "union")]` | 0.57 (25%) :white_check_mark: | 1.00 (1%)  |
| `["collection", "set operations", ("Vector", "Int", "intersect")]` | 0.96 (25%)  | 1.07 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "setdiff", "BitSet")]` | 0.95 (25%)  | 1.06 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "setdiff", "Set")]` | 0.94 (25%)  | 1.06 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "setdiff", "Vector")]` | 0.94 (25%)  | 1.06 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "symdiff", "BitSet")]` | 0.96 (25%)  | 1.04 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "symdiff", "BitSet", "BitSet")]` | 0.97 (25%)  | 1.04 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "symdiff", "Set")]` | 0.98 (25%)  | 1.04 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "symdiff", "Set", "Set")]` | 0.96 (25%)  | 1.04 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "symdiff", "Vector")]` | 0.99 (25%)  | 1.04 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "symdiff", "Vector", "Vector")]` | 0.97 (25%)  | 1.04 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "union")]` | 0.98 (25%)  | 1.07 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "union", "BitSet")]` | 0.96 (25%)  | 1.07 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "union", "BitSet", "BitSet")]` | 0.96 (25%)  | 1.07 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "union", "Set")]` | 0.96 (25%)  | 1.07 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "union", "Set", "Set")]` | 0.96 (25%)  | 1.07 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "union", "Vector")]` | 0.97 (25%)  | 1.07 (1%) :x: |
| `["collection", "set operations", ("Vector", "Int", "union", "Vector", "Vector")]` | 0.97 (25%)  | 1.07 (1%) :x: |
| `["find", "findall", ("> q0.5", "Vector{Bool}")]` | 0.90 (5%) :white_check_mark: | 1.03 (1%) :x: |
| `["find", "findall", ("> q0.5", "Vector{Float32}")]` | 0.79 (5%) :white_check_mark: | 1.01 (1%) :x: |
| `["find", "findall", ("> q0.5", "Vector{Float64}")]` | 0.84 (5%) :white_check_mark: | 1.01 (1%) :x: |
| `["find", "findall", ("> q0.5", "Vector{Int64}")]` | 0.93 (5%) :white_check_mark: | 1.01 (1%) :x: |
| `["find", "findall", ("> q0.5", "Vector{Int8}")]` | 0.84 (5%) :white_check_mark: | 1.01 (1%) :x: |
| `["find", "findall", ("> q0.5", "Vector{UInt64}")]` | 0.94 (5%) :white_check_mark: | 1.01 (1%) :x: |
| `["find", "findall", ("> q0.5", "Vector{UInt8}")]` | 0.88 (5%) :white_check_mark: | 1.01 (1%) :x: |
| `["find", "findall", ("BitVector", "10-90")]` | 0.91 (5%) :white_check_mark: | 1.00 (1%)  |
| `["find", "findall", ("BitVector", "50-50")]` | 0.80 (5%) :white_check_mark: | 1.03 (1%) :x: |
| `["find", "findall", ("BitVector", "90-10")]` | 0.88 (5%) :white_check_mark: | 1.14 (1%) :x: |
| `["find", "findall", ("Vector{Bool}", "50-50")]` | 0.98 (5%)  | 1.03 (1%) :x: |
| `["find", "findall", ("Vector{Bool}", "90-10")]` | 0.93 (5%) :white_check_mark: | 1.14 (1%) :x: |
| `["find", "findall", ("ispos", "Vector{Bool}")]` | 0.87 (5%) :white_check_mark: | 1.03 (1%) :x: |
| `["find", "findall", ("ispos", "Vector{Float32}")]` | 0.57 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["find", "findall", ("ispos", "Vector{Float64}")]` | 0.89 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["find", "findall", ("ispos", "Vector{Int64}")]` | 0.83 (5%) :white_check_mark: | 1.00 (1%)  |
| `["find", "findall", ("ispos", "Vector{Int8}")]` | 0.82 (5%) :white_check_mark: | 1.04 (1%) :x: |
| `["find", "findall", ("ispos", "Vector{UInt64}")]` | 0.56 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["find", "findall", ("ispos", "Vector{UInt8}")]` | 0.91 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["find", "findnext", ("ispos", "Vector{Float32}")]` | 0.91 (5%) :white_check_mark: | 1.00 (1%)  |
| `["find", "findnext", ("ispos", "Vector{Int8}")]` | 0.92 (5%) :white_check_mark: | 1.00 (1%)  |
| `["find", "findprev", ("ispos", "Vector{UInt8}")]` | 0.89 (5%) :white_check_mark: | 1.00 (1%)  |
| `["inference", "allinference", "Base.init_stdio(::Ptr{Cvoid})"]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["inference", "allinference", "REPL.REPLCompletions.completions"]` | 0.99 (5%)  | 1.01 (1%) :x: |
| `["inference", "allinference", "many_global_refs"]` | 1.01 (5%)  | 1.01 (1%) :x: |
| `["inference", "allinference", "many_invoke_calls"]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["inference", "optimization", "Base.init_stdio(::Ptr{Cvoid})"]` | 1.00 (5%)  | 1.01 (1%) :x: |
| `["inference", "optimization", "broadcasting"]` | 0.96 (5%)  | 1.02 (1%) :x: |
| `["inference", "optimization", "many_const_calls"]` | 0.93 (5%) :white_check_mark: | 1.00 (1%)  |
| `["inference", "optimization", "many_global_refs"]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["inference", "optimization", "many_invoke_calls"]` | 0.98 (5%)  | 1.03 (1%) :x: |
| `["inference", "optimization", "many_method_matches"]` | 1.00 (5%)  | 1.01 (1%) :x: |
| `["inference", "optimization", "many_opaque_closures"]` | 0.97 (5%)  | 1.04 (1%) :x: |
| `["io", "array_limit", ("display", "Matrix{Float64}(10000, 10000)")]` | 0.89 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["io", "array_limit", ("display", "Matrix{Float64}(100000000, 1)")]` | 0.92 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["io", "array_limit", ("display", "Vector{Float64}(100000000,)")]` | 0.90 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["io", "serialization", ("deserialize", "Matrix{Float64}")]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["io", "serialization", ("deserialize", "Vector{String}")]` | 0.97 (5%)  | 1.01 (1%) :x: |
| `["linalg", "arithmetic", ("*", "Matrix", "Matrix", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "Matrix", "Matrix", 256)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(Bidiagonal)", "Vector", 256)]` | 0.37 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("*", "typename(Bidiagonal)", "typename(Bidiagonal)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(Bidiagonal)", "typename(Bidiagonal)", 256)]` | 0.93 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(Diagonal)", "Vector", 256)]` | 0.29 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("*", "typename(Diagonal)", "typename(Diagonal)", 256)]` | 0.36 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("*", "typename(LowerTriangular)", "typename(LowerTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(LowerTriangular)", "typename(LowerTriangular)", 256)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(SymTridiagonal)", "Vector", 256)]` | 0.38 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("*", "typename(SymTridiagonal)", "typename(SymTridiagonal)", 1024)]` | 0.91 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(SymTridiagonal)", "typename(SymTridiagonal)", 256)]` | 1.01 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(Tridiagonal)", "Vector", 256)]` | 0.42 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("*", "typename(Tridiagonal)", "typename(Tridiagonal)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(Tridiagonal)", "typename(Tridiagonal)", 256)]` | 0.93 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(UpperTriangular)", "typename(UpperTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("*", "typename(UpperTriangular)", "typename(UpperTriangular)", 256)]` | 0.99 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("+", "Matrix", "Matrix", 1024)]` | 1.01 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("+", "Matrix", "Matrix", 256)]` | 0.63 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("+", "typename(Bidiagonal)", "typename(Bidiagonal)", 256)]` | 0.54 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("+", "typename(Diagonal)", "typename(Diagonal)", 256)]` | 0.33 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("+", "typename(LowerTriangular)", "typename(LowerTriangular)", 1024)]` | 1.06 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("+", "typename(LowerTriangular)", "typename(LowerTriangular)", 256)]` | 0.56 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("+", "typename(SymTridiagonal)", "typename(SymTridiagonal)", 256)]` | 0.43 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("+", "typename(Tridiagonal)", "typename(Tridiagonal)", 256)]` | 0.36 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("+", "typename(UpperTriangular)", "typename(UpperTriangular)", 1024)]` | 1.03 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("+", "typename(UpperTriangular)", "typename(UpperTriangular)", 256)]` | 0.57 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("-", "Matrix", "Matrix", 1024)]` | 0.98 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("-", "Matrix", "Matrix", 256)]` | 0.62 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("-", "typename(Bidiagonal)", "typename(Bidiagonal)", 256)]` | 0.46 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("-", "typename(Diagonal)", "typename(Diagonal)", 256)]` | 0.37 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("-", "typename(LowerTriangular)", "typename(LowerTriangular)", 1024)]` | 1.04 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("-", "typename(LowerTriangular)", "typename(LowerTriangular)", 256)]` | 0.56 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("-", "typename(SymTridiagonal)", "typename(SymTridiagonal)", 256)]` | 0.42 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("-", "typename(Tridiagonal)", "typename(Tridiagonal)", 256)]` | 0.47 (45%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "arithmetic", ("-", "typename(UpperTriangular)", "typename(UpperTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("-", "typename(UpperTriangular)", "typename(UpperTriangular)", 256)]` | 0.56 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("/", "Matrix", "Matrix", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("/", "Matrix", "Matrix", 256)]` | 0.98 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("/", "typename(LowerTriangular)", "typename(LowerTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("/", "typename(LowerTriangular)", "typename(LowerTriangular)", 256)]` | 1.01 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("/", "typename(UpperTriangular)", "typename(UpperTriangular)", 1024)]` | 1.01 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("/", "typename(UpperTriangular)", "typename(UpperTriangular)", 256)]` | 0.96 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "Matrix", "Matrix", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "Matrix", "Matrix", 256)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "Matrix", "Vector", 1024)]` | 0.99 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "Matrix", "Vector", 256)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "typename(LowerTriangular)", "typename(LowerTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "typename(LowerTriangular)", "typename(LowerTriangular)", 256)]` | 0.97 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "typename(SymTridiagonal)", "Vector", 1024)]` | 0.93 (45%)  | 1.03 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "typename(UpperTriangular)", "typename(UpperTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("\\", "typename(UpperTriangular)", "typename(UpperTriangular)", 256)]` | 0.96 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("exp", "typename(Hermitian)", 1024)]` | 1.00 (45%)  | 1.06 (1%) :x: |
| `["linalg", "arithmetic", ("exp", "typename(Hermitian)", 256)]` | 1.00 (45%)  | 1.06 (1%) :x: |
| `["linalg", "arithmetic", ("log", "typename(Hermitian)", 1024)]` | 1.00 (45%)  | 1.06 (1%) :x: |
| `["linalg", "arithmetic", ("log", "typename(Hermitian)", 256)]` | 1.00 (45%)  | 1.06 (1%) :x: |
| `["linalg", "arithmetic", ("sqrt", "NPDUpperTriangular", 1024)]` | 1.00 (45%)  | 1.06 (1%) :x: |
| `["linalg", "arithmetic", ("sqrt", "NPDUpperTriangular", 256)]` | 1.00 (45%)  | 1.06 (1%) :x: |
| `["linalg", "arithmetic", ("sqrt", "typename(Hermitian)", 1024)]` | 1.00 (45%)  | 1.06 (1%) :x: |
| `["linalg", "arithmetic", ("sqrt", "typename(Hermitian)", 256)]` | 1.00 (45%)  | 1.06 (1%) :x: |
| `["linalg", "arithmetic", ("sqrt", "typename(UnitUpperTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("sqrt", "typename(UnitUpperTriangular)", 256)]` | 0.99 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("sqrt", "typename(UpperTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "arithmetic", ("sqrt", "typename(UpperTriangular)", 256)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "blas", "gemm"]` | 1.01 (40%)  | 1.12 (1%) :x: |
| `["linalg", "blas", "herk"]` | 1.00 (40%)  | 1.06 (1%) :x: |
| `["linalg", "blas", "scal"]` | 0.56 (40%) :white_check_mark: | 1.00 (1%)  |
| `["linalg", "blas", "symm"]` | 1.01 (40%)  | 1.12 (1%) :x: |
| `["linalg", "blas", "syrk"]` | 1.00 (40%)  | 1.12 (1%) :x: |
| `["linalg", "blas", "trmm"]` | 0.99 (40%)  | 1.12 (1%) :x: |
| `["linalg", "blas", "trsm"]` | 0.99 (40%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("cholesky", "Matrix", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("cholesky", "Matrix", 256)]` | 0.99 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("eigen", "Matrix", 1024)]` | 1.00 (45%)  | 1.09 (1%) :x: |
| `["linalg", "factorization", ("eigen", "Matrix", 256)]` | 1.00 (45%)  | 1.08 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(Bidiagonal)", 1024)]` | 0.99 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(Bidiagonal)", 256)]` | 0.90 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(Diagonal)", 1024)]` | 0.96 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(Diagonal)", 256)]` | 0.93 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(LowerTriangular)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(LowerTriangular)", 256)]` | 0.99 (45%)  | 1.10 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(SymTridiagonal)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(SymTridiagonal)", 256)]` | 1.00 (45%)  | 1.11 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(UpperTriangular)", 1024)]` | 1.01 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("eigen", "typename(UpperTriangular)", 256)]` | 1.00 (45%)  | 1.10 (1%) :x: |
| `["linalg", "factorization", ("lu", "Matrix", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("lu", "Matrix", 256)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("qr", "Matrix", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("qr", "Matrix", 256)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("schur", "Matrix", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("schur", "Matrix", 256)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("svd", "Matrix", 1024)]` | 1.01 (45%)  | 1.08 (1%) :x: |
| `["linalg", "factorization", ("svd", "Matrix", 256)]` | 1.00 (45%)  | 1.07 (1%) :x: |
| `["linalg", "factorization", ("svd", "typename(Bidiagonal)", 1024)]` | 0.99 (45%)  | 1.07 (1%) :x: |
| `["linalg", "factorization", ("svd", "typename(Bidiagonal)", 256)]` | 0.99 (45%)  | 1.07 (1%) :x: |
| `["linalg", "factorization", ("svd", "typename(Diagonal)", 1024)]` | 1.00 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("svd", "typename(Diagonal)", 256)]` | 0.88 (45%)  | 1.12 (1%) :x: |
| `["linalg", "factorization", ("svd", "typename(LowerTriangular)", 1024)]` | 1.00 (45%)  | 1.09 (1%) :x: |
| `["linalg", "factorization", ("svd", "typename(LowerTriangular)", 256)]` | 1.00 (45%)  | 1.08 (1%) :x: |
| `["linalg", "factorization", ("svd", "typename(UpperTriangular)", 1024)]` | 1.01 (45%)  | 1.09 (1%) :x: |
| `["linalg", "factorization", ("svd", "typename(UpperTriangular)", 256)]` | 1.00 (45%)  | 1.08 (1%) :x: |
| `["micro", "mandel"]` | 1.00 (5%)  | 1.15 (1%) :x: |
| `["micro", "quicksort"]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["micro", "randmatmul"]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["micro", "randmatstat"]` | 1.03 (5%)  | 1.07 (1%) :x: |
| `["misc", "18129"]` | 1.00 (5%)  | 1.06 (1%) :x: |
| `["misc", "23042", "ComplexF32"]` | 0.82 (5%) :white_check_mark: | 1.00 (1%)  |
| `["misc", "23042", "ComplexF64"]` | 0.52 (5%) :white_check_mark: | 1.00 (1%)  |
| `["misc", "23042", "Float32"]` | 0.89 (5%) :white_check_mark: | 1.00 (1%)  |
| `["misc", "23042", "Float64"]` | 0.86 (5%) :white_check_mark: | 1.00 (1%)  |
| `["misc", "bitshift", ("Int", "Int")]` | 1.08 (5%) :x: | 1.00 (1%)  |
| `["misc", "bitshift", ("Int", "UInt")]` | 1.08 (5%) :x: | 1.00 (1%)  |
| `["misc", "bitshift", ("UInt", "UInt")]` | 0.93 (5%) :white_check_mark: | 1.00 (1%)  |
| `["misc", "iterators", "zip(1:1)"]` | 1.16 (5%) :x: | 1.00 (1%)  |
| `["misc", "iterators", "zip(1:1, 1:1, 1:1)"]` | 0.89 (5%) :white_check_mark: | 1.00 (1%)  |
| `["misc", "iterators", "zip(1:1000)"]` | 0.50 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["misc", "iterators", "zip(1:1000, 1:1000)"]` | 0.38 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["misc", "iterators", "zip(1:1000, 1:1000, 1:1000)"]` | 0.51 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["misc", "iterators", "zip(1:1000, 1:1000, 1:1000, 1:1000)"]` | 0.37 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["misc", "julia", ("parse", "array")]` | 1.03 (5%)  | 1.02 (1%) :x: |
| `["misc", "julia", ("parse", "function")]` | 1.13 (5%) :x: | 1.01 (1%) :x: |
| `["misc", "julia", ("parse", "nested")]` | 1.03 (5%)  | 1.01 (1%) :x: |
| `["misc", "repeat", (200, 1, 24)]` | 0.97 (5%)  | 1.06 (1%) :x: |
| `["misc", "repeat", (200, 24, 1)]` | 0.58 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["problem", "chaosgame", "chaosgame"]` | 1.01 (5%)  | 1.12 (1%) :x: |
| `["problem", "fem", "sparse_fem"]` | 1.12 (5%) :x: | 1.01 (1%)  |
| `["problem", "grigoriadis khachiyan", "grigoriadis_khachiyan"]` | 0.93 (5%) :white_check_mark: | 1.05 (1%) :x: |
| `["problem", "laplacian", "laplace_iter_sub"]` | 1.01 (5%)  | 1.06 (1%) :x: |
| `["problem", "laplacian", "laplace_iter_vec"]` | 1.01 (5%)  | 1.06 (1%) :x: |
| `["problem", "laplacian", "laplace_sparse_matvec"]` | 1.00 (5%)  | 1.04 (1%) :x: |
| `["problem", "monte carlo", "euro_option_devec"]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["problem", "monte carlo", "euro_option_vec"]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["problem", "seismic", ("seismic", "Float32")]` | 0.94 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["problem", "seismic", ("seismic", "Float64")]` | 0.95 (5%)  | 1.01 (1%) :x: |
| `["problem", "simplex", "simplex"]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["problem", "spellcheck", "spellcheck"]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["problem", "stockcorr", "stockcorr"]` | 0.99 (5%)  | 1.03 (1%) :x: |
| `["problem", "ziggurat", "ziggurat"]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["random", "collections", ("rand!", "ImplicitRNG", "large String")]` | 0.97 (25%)  | 1.12 (1%) :x: |
| `["random", "collections", ("rand!", "MersenneTwister", "large String")]` | 0.96 (25%)  | 1.12 (1%) :x: |
| `["random", "collections", ("rand!", "RandomDevice", "large String")]` | 1.00 (25%)  | 1.12 (1%) :x: |
| `["random", "sequences", ("randcycle", "MersenneTwister", "1000")]` | 0.95 (25%)  | 1.02 (1%) :x: |
| `["random", "sequences", ("randperm", "MersenneTwister", "1000")]` | 0.98 (25%)  | 1.02 (1%) :x: |
| `["scalar", "acosh", ("one", "Float32")]` | 1.07 (5%) :x: | 1.00 (1%)  |
| `["scalar", "acosh", ("one", "Float64")]` | 0.94 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "asin", ("0.5 <= abs(x) < 0.975", "negative argument", "Float32")]` | 0.91 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "asinh", ("very small", "positive argument", "Float64")]` | 0.95 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "atan2", ("x one", "Float64")]` | 1.69 (5%) :x: | 1.00 (1%)  |
| `["scalar", "atanh", ("0.5 <= abs(x) < 1", "negative argument", "Float64")]` | 1.19 (5%) :x: | 1.00 (1%)  |
| `["scalar", "atanh", ("0.5 <= abs(x) < 1", "positive argument", "Float64")]` | 1.19 (5%) :x: | 1.00 (1%)  |
| `["scalar", "atanh", ("zero", "Float32")]` | 0.92 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "cbrt", ("zero", "Float32")]` | 0.94 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "exp2", ("2pow35", "negative argument", "Float32")]` | 0.89 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "exp2", ("2pow35", "negative argument", "Float64")]` | 1.09 (5%) :x: | 1.00 (1%)  |
| `["scalar", "expm1", ("large", "positive argument", "Float32")]` | 0.95 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "expm1", ("medium", "positive argument", "Float32")]` | 0.95 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "expm1", ("small", "negative argument", "Float64")]` | 0.92 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "expm1", ("zero", "Float64")]` | 0.92 (5%) :white_check_mark: | 1.00 (1%)  |
| `["scalar", "rem_pio2", ("argument reduction (paynehanek) abs(x) < 2.0^52", "negative argument", "Float64")]` | 0.94 (5%) :white_check_mark: | 1.00 (1%)  |
| `["shootout", "binary_trees"]` | 0.93 (5%) :white_check_mark: | 1.00 (1%)  |
| `["shootout", "revcomp"]` | 0.99 (25%)  | 1.03 (1%) :x: |
| `["sort", "issues", "inplace sorting of a view"]` | 0.99 (20%)  | 1.06 (1%) :x: |
| `["sort", "issues", "partialsort!(rand(10_000), 1:3, rev=true)"]` | 0.98 (20%)  | 1.07 (1%) :x: |
| `["sort", "issues", "partialsort(rand(10_000), 10_000)"]` | 0.96 (20%)  | 1.03 (1%) :x: |
| `["sort", "issues", "sortperm on a view (Float64)"]` | 1.00 (20%)  | 1.02 (1%) :x: |
| `["sort", "issues", "sortperm on a view (Int)"]` | 1.00 (20%)  | 1.02 (1%) :x: |
| `["sort", "issues", "sortperm(collect(1000000:-1:1))"]` | 0.99 (20%)  | 1.02 (1%) :x: |
| `["sort", "issues", "sortperm(rand(10^5))"]` | 1.01 (20%)  | 1.06 (1%) :x: |
| `["sort", "issues", "sortperm(rand(10^7))"]` | 1.09 (20%)  | 1.05 (1%) :x: |
| `["sort", "length = 1000", "Float64 unions with missing"]` | 0.96 (20%)  | 1.14 (1%) :x: |
| `["sort", "length = 1000", "Int unions with missing"]` | 0.97 (20%)  | 1.14 (1%) :x: |
| `["sort", "length = 1000", "descending"]` | 0.82 (20%)  | 1.02 (1%) :x: |
| `["sort", "length = 1000", "mixed eltype with by order"]` | 0.97 (20%)  | 1.02 (1%) :x: |
| `["sort", "length = 1000", "sort!(rand(2n, 2n, n); dims=1)"]` | 0.98 (20%)  | 1.11 (1%) :x: |
| `["sort", "length = 1000", "sort!(rand(2n, 2n, n); dims=2)"]` | 1.00 (20%)  | 1.11 (1%) :x: |
| `["sort", "length = 1000", "sort!(rand(2n, 2n, n); dims=3)"]` | 0.99 (20%)  | 1.11 (1%) :x: |
| `["sort", "length = 1000", "sort!(rand(Int, length))"]` | 0.96 (20%)  | 1.06 (1%) :x: |
| `["sort", "length = 1000", "sort(rand(2n, 2n, n); dims=1)"]` | 0.99 (20%)  | 1.11 (1%) :x: |
| `["sort", "length = 1000", "sort(rand(2n, 2n, n); dims=2)"]` | 0.96 (20%)  | 1.11 (1%) :x: |
| `["sort", "length = 1000", "sort(rand(2n, 2n, n); dims=3)"]` | 0.94 (20%)  | 1.11 (1%) :x: |
| `["sort", "length = 1000", "sort(randn(length))"]` | 0.99 (20%)  | 1.02 (1%) :x: |
| `["sort", "length = 1000", "sortperm(rand(length))"]` | 1.00 (20%)  | 1.02 (1%) :x: |
| `["sort", "length = 10000", "Float64 unions with missing"]` | 0.93 (20%)  | 1.07 (1%) :x: |
| `["sort", "length = 10000", "Int unions with missing"]` | 1.00 (20%)  | 1.07 (1%) :x: |
| `["sort", "length = 10000", "descending"]` | 0.92 (20%)  | 1.02 (1%) :x: |
| `["sort", "length = 10000", "mixed eltype with by order"]` | 0.95 (20%)  | 1.02 (1%) :x: |
| `["sort", "length = 10000", "sort!(rand(2n, 2n, n); dims=1)"]` | 1.02 (20%)  | 1.03 (1%) :x: |
| `["sort", "length = 10000", "sort!(rand(2n, 2n, n); dims=2)"]` | 1.01 (20%)  | 1.03 (1%) :x: |
| `["sort", "length = 10000", "sort!(rand(2n, 2n, n); dims=3)"]` | 1.00 (20%)  | 1.03 (1%) :x: |
| `["sort", "length = 10000", "sort!(rand(Int, length))"]` | 0.98 (20%)  | 1.04 (1%) :x: |
| `["sort", "length = 10000", "sort(rand(2n, 2n, n); dims=1)"]` | 1.01 (20%)  | 1.03 (1%) :x: |
| `["sort", "length = 10000", "sort(rand(2n, 2n, n); dims=2)"]` | 0.99 (20%)  | 1.03 (1%) :x: |
| `["sort", "length = 10000", "sort(rand(2n, 2n, n); dims=3)"]` | 1.02 (20%)  | 1.03 (1%) :x: |
| `["sort", "length = 10000", "sort(randn(length))"]` | 0.99 (20%)  | 1.04 (1%) :x: |
| `["sort", "length = 10000", "sortperm(rand(length))"]` | 1.00 (20%)  | 1.02 (1%) :x: |
| `["sparse", "arithmetic", ("unary minus", "(20000, 20000)")]` | 1.01 (30%)  | 1.02 (1%) :x: |
| `["sparse", "arithmetic", ("unary minus", "(600, 600)")]` | 0.66 (30%) :white_check_mark: | 1.13 (1%) :x: |
| `["sparse", "constructors", ("Bidiagonal", 1000)]` | 0.50 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "constructors", ("Diagonal", 1000)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["sparse", "constructors", ("IJV", 1000)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["sparse", "constructors", ("SymTridiagonal", 100)]` | 0.64 (5%) :white_check_mark: | 1.04 (1%) :x: |
| `["sparse", "constructors", ("SymTridiagonal", 1000)]` | 0.56 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "constructors", ("Tridiagonal", 100)]` | 0.68 (5%) :white_check_mark: | 1.04 (1%) :x: |
| `["sparse", "constructors", ("Tridiagonal", 1000)]` | 0.59 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "index", ("spmat", "OneTo", 100)]` | 0.82 (30%)  | 1.01 (1%) :x: |
| `["sparse", "index", ("spmat", "array", 1000)]` | 1.03 (30%)  | 1.01 (1%) :x: |
| `["sparse", "index", ("spmat", "col", "array", 1000)]` | 0.94 (30%)  | 1.02 (1%) :x: |
| `["sparse", "index", ("spmat", "col", "logical", 1000)]` | 0.78 (30%)  | 1.02 (1%) :x: |
| `["sparse", "index", ("spmat", "logical", 1000)]` | 0.99 (30%)  | 1.07 (1%) :x: |
| `["sparse", "index", ("spmat", "range", 100)]` | 0.83 (30%)  | 1.01 (1%) :x: |
| `["sparse", "index", ("spmat", "row", "logical", 1000)]` | 0.96 (30%)  | 1.02 (1%) :x: |
| `["sparse", "index", ("spvec", "array", 1000)]` | 1.00 (30%)  | 1.02 (1%) :x: |
| `["sparse", "index", ("spvec", "array", 10000)]` | 0.99 (30%)  | 1.02 (1%) :x: |
| `["sparse", "index", ("spvec", "array", 100000)]` | 1.00 (30%)  | 1.06 (1%) :x: |
| `["sparse", "index", ("spvec", "logical", 1000)]` | 0.93 (30%)  | 1.03 (1%) :x: |
| `["sparse", "index", ("spvec", "logical", 10000)]` | 1.01 (30%)  | 1.02 (1%) :x: |
| `["sparse", "index", ("spvec", "range", 100000)]` | 0.69 (30%) :white_check_mark: | 1.08 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B!", "sparse 4000x40, dense 40x40 -> dense 4000x40")]` | 0.64 (30%) :white_check_mark: | 1.00 (1%)  |
| `["sparse", "matmul", ("A_mul_B", "dense 500x5, sparse 5x5 -> dense 500x5")]` | 0.87 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "dense 50x5, sparse 5x50 -> dense 50x50")]` | 0.86 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "dense 50x50, sparse 50x50 -> dense 50x50")]` | 0.85 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "dense 5x5, sparse 5x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "dense 5x50, sparse 50x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "dense 5x500, sparse 500x500 -> dense 5x500")]` | 0.99 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "sparse 500x5, dense 5x5 -> dense 500x5")]` | 0.42 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "sparse 500x50, dense 50x5 -> dense 500x5")]` | 0.57 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "sparse 500x500, dense 500x5 -> dense 500x5")]` | 0.89 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "sparse 50x5, dense 5x50 -> dense 50x50")]` | 0.59 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "sparse 50x50, dense 50x50 -> dense 50x50")]` | 0.88 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "sparse 50x500, dense 500x5 -> dense 50x5")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "sparse 5x5, dense 5x500 -> dense 5x500")]` | 0.90 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_B", "sparse 5x50, dense 50x50 -> dense 5x50")]` | 0.98 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc!", "sparse 2000x20, dense 20x20 -> dense 2000x20")]` | 0.46 (30%) :white_check_mark: | 1.00 (1%)  |
| `["sparse", "matmul", ("A_mul_Bc!", "sparse 200x20, dense 200x20 -> dense 200x200")]` | 0.70 (30%) :white_check_mark: | 1.00 (1%)  |
| `["sparse", "matmul", ("A_mul_Bc", "dense 500x5, sparse 5x5 -> dense 500x5")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "dense 50x5, sparse 50x5 -> dense 50x50")]` | 0.96 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "dense 50x50, sparse 50x50 -> dense 50x50")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "dense 50x50, sparse 5x50 -> dense 50x5")]` | 0.88 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "dense 5x5, sparse 500x5 -> dense 5x500")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "dense 5x50, sparse 500x50 -> dense 5x500")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "dense 5x500, sparse 500x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "dense 5x500, sparse 50x500 -> dense 5x50")]` | 0.94 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "sparse 500x5, dense 5x5 -> dense 500x5")]` | 0.40 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "sparse 500x50, dense 5x50 -> dense 500x5")]` | 0.58 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "sparse 500x500, dense 5x500 -> dense 500x5")]` | 0.91 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "sparse 50x5, dense 50x5 -> dense 50x50")]` | 0.60 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "sparse 50x50, dense 50x50 -> dense 50x50")]` | 0.90 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "sparse 50x500, dense 5x500 -> dense 50x5")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "sparse 5x5, dense 500x5 -> dense 5x500")]` | 0.91 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bc", "sparse 5x50, dense 50x50 -> dense 5x50")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt!", "sparse 4000x40, dense 40x40 -> dense 4000x40")]` | 0.67 (30%) :white_check_mark: | 1.00 (1%)  |
| `["sparse", "matmul", ("A_mul_Bt", "dense 500x5, sparse 5x5 -> dense 500x5")]` | 0.86 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "dense 50x5, sparse 50x5 -> dense 50x50")]` | 0.86 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "dense 50x50, sparse 50x50 -> dense 50x50")]` | 0.86 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "dense 5x5, sparse 500x5 -> dense 5x500")]` | 1.00 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "dense 5x50, sparse 500x50 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "dense 5x500, sparse 500x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "sparse 500x5, dense 5x5 -> dense 500x5")]` | 0.42 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "sparse 500x50, dense 5x50 -> dense 500x5")]` | 0.58 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "sparse 500x500, dense 5x500 -> dense 500x5")]` | 0.89 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "sparse 50x5, dense 50x5 -> dense 50x50")]` | 0.59 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "sparse 50x50, dense 50x50 -> dense 50x50")]` | 0.88 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "sparse 50x500, dense 5x500 -> dense 50x5")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "sparse 5x5, dense 500x5 -> dense 5x500")]` | 0.90 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("A_mul_Bt", "sparse 5x50, dense 50x50 -> dense 5x50")]` | 0.98 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B!", "sparse 20x2000, dense 20x20 -> dense 2000x20")]` | 0.68 (30%) :white_check_mark: | 1.00 (1%)  |
| `["sparse", "matmul", ("Ac_mul_B", "dense 500x5, sparse 500x50 -> dense 5x50")]` | 0.93 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "dense 500x5, sparse 500x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "dense 50x5, sparse 50x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "dense 50x50, sparse 50x5 -> dense 50x5")]` | 0.94 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "dense 50x50, sparse 50x50 -> dense 50x50")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "dense 5x5, sparse 5x500 -> dense 5x500")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "dense 5x50, sparse 5x50 -> dense 50x50")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "dense 5x500, sparse 5x5 -> dense 500x5")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "sparse 500x50, dense 500x5 -> dense 50x5")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "sparse 500x500, dense 500x5 -> dense 500x5")]` | 0.90 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "sparse 50x5, dense 50x50 -> dense 5x50")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "sparse 50x50, dense 50x50 -> dense 50x50")]` | 0.92 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "sparse 50x500, dense 50x5 -> dense 500x5")]` | 0.75 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "sparse 5x5, dense 5x500 -> dense 5x500")]` | 1.01 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "sparse 5x50, dense 5x50 -> dense 50x50")]` | 0.76 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_B", "sparse 5x500, dense 5x5 -> dense 500x5")]` | 0.65 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc!", "dense 200x200, sparse 200x200 -> dense 200x200")]` | 0.99 (30%)  | 1.12 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc!", "dense 200x200, sparse 20x200 -> dense 200x20")]` | 0.97 (30%)  | 1.12 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc!", "dense 20x200, sparse 200x20 -> dense 200x200")]` | 1.00 (30%)  | 1.12 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc!", "dense 20x2000, sparse 20x20 -> dense 2000x20")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "dense 500x5, sparse 500x500 -> dense 5x500")]` | 0.99 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "dense 500x5, sparse 50x500 -> dense 5x50")]` | 0.96 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "dense 50x5, sparse 500x50 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "dense 50x50, sparse 50x50 -> dense 50x50")]` | 0.99 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "dense 50x50, sparse 5x50 -> dense 50x5")]` | 0.92 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "dense 5x5, sparse 500x5 -> dense 5x500")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "dense 5x50, sparse 50x5 -> dense 50x50")]` | 0.96 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "dense 5x500, sparse 5x5 -> dense 500x5")]` | 0.96 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "sparse 500x50, dense 5x500 -> dense 50x5")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "sparse 500x500, dense 5x500 -> dense 500x5")]` | 0.92 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "sparse 50x5, dense 50x50 -> dense 5x50")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "sparse 50x50, dense 50x50 -> dense 50x50")]` | 0.91 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "sparse 50x500, dense 5x50 -> dense 500x5")]` | 0.76 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "sparse 5x5, dense 500x5 -> dense 5x500")]` | 0.92 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "sparse 5x50, dense 50x5 -> dense 50x50")]` | 0.96 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("Ac_mul_Bc", "sparse 5x500, dense 5x5 -> dense 500x5")]` | 0.67 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "dense 500x5, sparse 500x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "dense 50x5, sparse 50x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "dense 50x50, sparse 50x50 -> dense 50x50")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "dense 5x5, sparse 5x500 -> dense 5x500")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "dense 5x50, sparse 5x50 -> dense 50x50")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "dense 5x500, sparse 5x5 -> dense 500x5")]` | 0.98 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "sparse 500x50, dense 500x5 -> dense 50x5")]` | 0.99 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "sparse 500x500, dense 500x5 -> dense 500x5")]` | 0.89 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "sparse 50x5, dense 50x50 -> dense 5x50")]` | 0.98 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "sparse 50x50, dense 50x50 -> dense 50x50")]` | 0.90 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "sparse 50x500, dense 50x5 -> dense 500x5")]` | 0.72 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "sparse 5x5, dense 5x500 -> dense 5x500")]` | 0.94 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "sparse 5x50, dense 5x50 -> dense 50x50")]` | 0.71 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_B", "sparse 5x500, dense 5x5 -> dense 500x5")]` | 0.70 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt!", "dense 400x400, sparse 400x400 -> dense 400x400")]` | 0.99 (30%)  | 1.12 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt!", "dense 400x400, sparse 40x400 -> dense 400x40")]` | 0.99 (30%)  | 1.12 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt!", "dense 40x400, sparse 400x40 -> dense 400x400")]` | 0.99 (30%)  | 1.12 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt!", "dense 40x4000, sparse 40x40 -> dense 4000x40")]` | 1.02 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "dense 500x5, sparse 500x500 -> dense 5x500")]` | 0.96 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "dense 50x5, sparse 500x50 -> dense 5x500")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "dense 50x50, sparse 50x50 -> dense 50x50")]` | 0.92 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "dense 5x5, sparse 500x5 -> dense 5x500")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "dense 5x50, sparse 50x5 -> dense 50x50")]` | 0.87 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "dense 5x500, sparse 5x5 -> dense 500x5")]` | 0.88 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "sparse 500x50, dense 5x500 -> dense 50x5")]` | 1.00 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "sparse 500x500, dense 5x500 -> dense 500x5")]` | 0.91 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "sparse 50x5, dense 50x50 -> dense 5x50")]` | 0.98 (30%)  | 1.01 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "sparse 50x50, dense 50x50 -> dense 50x50")]` | 0.90 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "sparse 50x500, dense 5x50 -> dense 500x5")]` | 0.76 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "sparse 5x5, dense 500x5 -> dense 5x500")]` | 0.91 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "sparse 5x50, dense 50x5 -> dense 50x50")]` | 0.97 (30%)  | 1.02 (1%) :x: |
| `["sparse", "matmul", ("At_mul_Bt", "sparse 5x500, dense 5x5 -> dense 500x5")]` | 0.69 (30%) :white_check_mark: | 1.02 (1%) :x: |
| `["sparse", "sparse matvec", "adjoint"]` | 1.02 (5%)  | 1.05 (1%) :x: |
| `["sparse", "sparse matvec", "non-adjoint"]` | 1.02 (5%)  | 1.05 (1%) :x: |
| `["sparse", "transpose", ("adjoint", "(20000, 10000)")]` | 1.00 (30%)  | 1.03 (1%) :x: |
| `["sparse", "transpose", ("adjoint", "(20000, 20000)")]` | 1.10 (30%)  | 1.04 (1%) :x: |
| `["sparse", "transpose", ("adjoint", "(600, 400)")]` | 0.83 (30%)  | 1.05 (1%) :x: |
| `["sparse", "transpose", ("adjoint", "(600, 600)")]` | 0.86 (30%)  | 1.13 (1%) :x: |
| `["sparse", "transpose", ("transpose!", "(20000, 20000)")]` | 1.30 (30%) :x: | 1.00 (1%)  |
| `["sparse", "transpose", ("transpose", "(20000, 10000)")]` | 1.00 (30%)  | 1.05 (1%) :x: |
| `["sparse", "transpose", ("transpose", "(20000, 20000)")]` | 1.01 (30%)  | 1.02 (1%) :x: |
| `["sparse", "transpose", ("transpose", "(600, 400)")]` | 0.82 (30%)  | 1.05 (1%) :x: |
| `["sparse", "transpose", ("transpose", "(600, 600)")]` | 0.82 (30%)  | 1.13 (1%) :x: |
| `["string", "==(::SubString, ::String)", "different"]` | 0.79 (5%) :white_check_mark: | 1.00 (1%)  |
| `["string", "repeat", "repeat str len 16"]` | 0.77 (5%) :white_check_mark: | 1.00 (1%)  |
| `["tuple", "linear algebra", ("matvec", "(16, 16)", "(16,)")]` | 1.13 (5%) :x: | 1.00 (1%)  |
| `["tuple", "linear algebra", ("matvec", "(2, 2)", "(2,)")]` | 0.93 (5%) :white_check_mark: | 1.00 (1%)  |
| `["tuple", "linear algebra", ("matvec", "(8, 8)", "(8,)")]` | 1.30 (5%) :x: | 1.00 (1%)  |
| `["tuple", "misc", "longtuple"]` | 0.72 (5%) :white_check_mark: | 1.00 (1%)  |
| `["tuple", "reduction", ("minimum", "(2, 2)")]` | 0.88 (5%) :white_check_mark: | 1.00 (1%)  |
| `["tuple", "reduction", ("minimum", "(2,)")]` | 0.93 (5%) :white_check_mark: | 1.00 (1%)  |
| `["tuple", "reduction", ("minimum", "(8,)")]` | 1.14 (5%) :x: | 1.00 (1%)  |
| `["tuple", "reduction", ("sum", "(2, 2)")]` | 1.07 (5%) :x: | 1.00 (1%)  |
| `["tuple", "reduction", ("sum", "(2,)")]` | 0.93 (5%) :white_check_mark: | 1.00 (1%)  |
| `["tuple", "reduction", ("sumabs", "(16,)")]` | 1.10 (5%) :x: | 1.00 (1%)  |
| `["tuple", "reduction", ("sumabs", "(2, 2)")]` | 1.14 (5%) :x: | 1.00 (1%)  |
| `["tuple", "reduction", ("sumabs", "(2,)")]` | 1.07 (5%) :x: | 1.00 (1%)  |
| `["tuple", "reduction", ("sumabs", "(4, 4)")]` | 1.06 (5%) :x: | 1.00 (1%)  |
| `["tuple", "reduction", ("sumabs", "(4,)")]` | 1.10 (5%) :x: | 1.00 (1%)  |
| `["tuple", "reduction", ("sumabs", "(8,)")]` | 0.92 (5%) :white_check_mark: | 1.00 (1%)  |
| `["union", "array", ("broadcast", "*", "BigInt", "(false, false)")]` | 0.91 (5%) :white_check_mark: | 1.00 (1%)  |
| `["union", "array", ("broadcast", "*", "Bool", "(false, true)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Bool", "(true, true)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "*", "ComplexF64", "(false, false)")]` | 0.95 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "*", "ComplexF64", "(false, true)")]` | 1.01 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("broadcast", "*", "ComplexF64", "(true, true)")]` | 1.01 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Float32", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Float32", "(false, true)")]` | 0.99 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Float32", "(true, true)")]` | 0.98 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Float64", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Int64", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Int8", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Int8", "(false, true)")]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "*", "Int8", "(true, true)")]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "abs", "BigInt", 0)]` | 0.93 (5%) :white_check_mark: | 1.01 (1%)  |
| `["union", "array", ("broadcast", "abs", "Bool", 1)]` | 0.95 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "abs", "ComplexF64", 0)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "abs", "Float32", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "abs", "Float32", 1)]` | 0.98 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("broadcast", "abs", "Float64", 0)]` | 0.82 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "abs", "Int64", 0)]` | 0.95 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "abs", "Int8", 0)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "abs", "Int8", 1)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "BigFloat", 0)]` | 0.92 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "BigFloat", 1)]` | 0.96 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "BigInt", 0)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "BigInt", 1)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "Bool", 1)]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "ComplexF64", 0)]` | 0.63 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "ComplexF64", 1)]` | 1.03 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "Float32", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "Float32", 1)]` | 0.99 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "Float64", 0)]` | 0.73 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "Int64", 0)]` | 0.91 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "Int8", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("broadcast", "identity", "Int8", 1)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "BigFloat", 0)]` | 0.93 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "BigFloat", 1)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "BigInt", 0)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "BigInt", 1)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "Bool", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "Bool", 1)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "ComplexF64", 0)]` | 0.65 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "ComplexF64", 1)]` | 1.01 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("collect", "all", "Float32", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "Float32", 1)]` | 0.98 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("collect", "all", "Float64", 0)]` | 0.73 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "Int64", 0)]` | 0.80 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "Int8", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "all", "Int8", 1)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("collect", "filter", "BigFloat", 0)]` | 0.95 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("collect", "filter", "BigFloat", 1)]` | 0.98 (5%)  | 1.05 (1%) :x: |
| `["union", "array", ("collect", "filter", "BigInt", 0)]` | 0.95 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("collect", "filter", "BigInt", 1)]` | 0.99 (5%)  | 1.05 (1%) :x: |
| `["union", "array", ("collect", "filter", "Bool", 0)]` | 0.98 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("collect", "filter", "Bool", 1)]` | 1.00 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("collect", "filter", "ComplexF64", 0)]` | 0.95 (5%)  | 1.04 (1%) :x: |
| `["union", "array", ("collect", "filter", "ComplexF64", 1)]` | 0.98 (5%)  | 1.03 (1%) :x: |
| `["union", "array", ("collect", "filter", "Float32", 0)]` | 0.95 (5%) :white_check_mark: | 1.09 (1%) :x: |
| `["union", "array", ("collect", "filter", "Float32", 1)]` | 0.96 (5%)  | 1.13 (1%) :x: |
| `["union", "array", ("collect", "filter", "Float64", 0)]` | 0.98 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("collect", "filter", "Float64", 1)]` | 0.97 (5%)  | 1.05 (1%) :x: |
| `["union", "array", ("collect", "filter", "Int64", 0)]` | 0.96 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("collect", "filter", "Int64", 1)]` | 0.97 (5%)  | 1.05 (1%) :x: |
| `["union", "array", ("collect", "filter", "Int8", 0)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("collect", "filter", "Int8", 1)]` | 1.00 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("map", "*", "BigInt", "(false, false)")]` | 0.90 (5%) :white_check_mark: | 1.00 (1%)  |
| `["union", "array", ("map", "*", "Bool", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "Bool", "(false, true)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "Bool", "(true, true)")]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "ComplexF64", "(false, false)")]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "ComplexF64", "(false, true)")]` | 1.02 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("map", "*", "ComplexF64", "(true, true)")]` | 1.01 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("map", "*", "Float32", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "Float32", "(false, true)")]` | 0.97 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("map", "*", "Float32", "(true, true)")]` | 0.97 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("map", "*", "Float64", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "Int64", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "Int8", "(false, false)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "Int8", "(false, true)")]` | 1.07 (5%) :x: | 1.02 (1%) :x: |
| `["union", "array", ("map", "*", "Int8", "(true, true)")]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "abs", "BigFloat", 0)]` | 0.94 (5%) :white_check_mark: | 1.00 (1%)  |
| `["union", "array", ("map", "abs", "BigInt", 0)]` | 0.93 (5%) :white_check_mark: | 1.01 (1%)  |
| `["union", "array", ("map", "abs", "Bool", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "abs", "Bool", 1)]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "abs", "ComplexF64", 0)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "abs", "Float32", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "abs", "Float32", 1)]` | 0.99 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("map", "abs", "Float64", 0)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "abs", "Int64", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "abs", "Int8", 0)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "abs", "Int8", 1)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "BigFloat", 0)]` | 0.95 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "BigFloat", 1)]` | 0.96 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "BigInt", 0)]` | 0.96 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "BigInt", 1)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "Bool", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "Bool", 1)]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "ComplexF64", 0)]` | 0.64 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "ComplexF64", 1)]` | 1.02 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("map", "identity", "Float32", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "Float32", 1)]` | 0.98 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("map", "identity", "Float64", 0)]` | 0.73 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "Int64", 0)]` | 0.93 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "Int8", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("map", "identity", "Int8", 1)]` | 1.03 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Bool", "(false, false)")]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Bool", "(false, true)")]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Bool", "(true, true)")]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "ComplexF64", "(false, false)")]` | 1.00 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "ComplexF64", "(false, true)")]` | 1.01 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "ComplexF64", "(true, true)")]` | 1.01 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Float32", "(false, false)")]` | 0.97 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Float32", "(false, true)")]` | 0.98 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Float32", "(true, true)")]` | 0.98 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Int64", "(true, true)")]` | 1.06 (5%) :x: | 1.00 (1%)  |
| `["union", "array", ("perf_binaryop", "*", "Int8", "(false, false)")]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Int8", "(false, true)")]` | 1.02 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_binaryop", "*", "Int8", "(true, true)")]` | 0.99 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_countequals", "BigInt")]` | 0.94 (5%) :white_check_mark: | 1.00 (1%)  |
| `["union", "array", ("perf_simplecopy", "BigFloat", 0)]` | 0.94 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "BigFloat", 1)]` | 0.96 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "BigInt", 0)]` | 0.93 (5%) :white_check_mark: | 1.02 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "BigInt", 1)]` | 0.96 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "Bool", 0)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "Bool", 1)]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "ComplexF64", 0)]` | 1.00 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "ComplexF64", 1)]` | 1.00 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "Float32", 0)]` | 0.98 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "Float32", 1)]` | 0.99 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "Int8", 0)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_simplecopy", "Int8", 1)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("perf_sum2", "BigFloat", 0)]` | 1.06 (5%) :x: | 1.00 (1%)  |
| `["union", "array", ("skipmissing", "collect", "BigFloat", 0)]` | 0.94 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "BigInt", 0)]` | 0.94 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Bool", 0)]` | 0.96 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "ComplexF64", 0)]` | 0.86 (5%) :white_check_mark: | 1.04 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Float32", 0)]` | 0.92 (5%) :white_check_mark: | 1.09 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Float64", 0)]` | 0.98 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Int64", 0)]` | 0.94 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Int8", 0)]` | 0.98 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Missing, BigFloat}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Missing, BigInt}", 1)]` | 0.97 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Missing, Bool}", 1)]` | 1.00 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Missing, ComplexF64}", 1)]` | 0.98 (5%)  | 1.04 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Missing, Float32}", 1)]` | 0.98 (5%)  | 1.09 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Missing, Float64}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Missing, Int64}", 1)]` | 0.98 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Missing, Int8}", 1)]` | 1.00 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Nothing, BigFloat}", 0)]` | 0.95 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Nothing, BigInt}", 0)]` | 0.97 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Nothing, Bool}", 0)]` | 0.98 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Nothing, ComplexF64}", 0)]` | 0.93 (5%) :white_check_mark: | 1.03 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Nothing, Float32}", 0)]` | 0.97 (5%)  | 1.13 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Nothing, Float64}", 0)]` | 0.94 (5%) :white_check_mark: | 1.05 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Nothing, Int64}", 0)]` | 0.97 (5%)  | 1.05 (1%) :x: |
| `["union", "array", ("skipmissing", "collect", "Union{Nothing, Int8}", 0)]` | 0.96 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "BigFloat", 0)]` | 0.92 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "BigInt", 0)]` | 0.90 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Bool", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "ComplexF64", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Float32", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Float64", 0)]` | 0.88 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Int64", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Int8", 0)]` | 0.97 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Missing, BigFloat}", 1)]` | 1.00 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Missing, BigInt}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Missing, Bool}", 1)]` | 1.02 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Missing, ComplexF64}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Missing, Float32}", 1)]` | 1.01 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Missing, Float64}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Missing, Int64}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Missing, Int8}", 1)]` | 1.01 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Nothing, BigFloat}", 0)]` | 0.92 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Nothing, BigInt}", 0)]` | 0.98 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Nothing, Bool}", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Nothing, ComplexF64}", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Nothing, Float32}", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Nothing, Float64}", 0)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Nothing, Int64}", 0)]` | 0.98 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "eachindex", "Union{Nothing, Int8}", 0)]` | 0.90 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "BigFloat", 0)]` | 0.98 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "BigInt", 0)]` | 0.99 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Bool", 0)]` | 1.00 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Float32", 0)]` | 0.99 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Float64", 0)]` | 0.96 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Int64", 0)]` | 0.99 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Int8", 0)]` | 0.99 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Missing, BigFloat}", 1)]` | 0.99 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Missing, BigInt}", 1)]` | 0.98 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Missing, Bool}", 1)]` | 1.00 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Missing, Float32}", 1)]` | 0.99 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Missing, Float64}", 1)]` | 0.99 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Missing, Int64}", 1)]` | 1.00 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Missing, Int8}", 1)]` | 0.99 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Nothing, BigFloat}", 0)]` | 1.01 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Nothing, BigInt}", 0)]` | 0.97 (5%)  | 1.12 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Nothing, Bool}", 0)]` | 1.02 (5%)  | 1.10 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Nothing, Float32}", 0)]` | 0.98 (5%)  | 1.03 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Nothing, Float64}", 0)]` | 0.99 (5%)  | 1.09 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Nothing, Int64}", 0)]` | 1.00 (5%)  | 1.09 (1%) :x: |
| `["union", "array", ("skipmissing", "filter", "Union{Nothing, Int8}", 0)]` | 1.02 (5%)  | 1.10 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "BigFloat", 0)]` | 0.91 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "BigInt", 0)]` | 0.90 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Bool", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "ComplexF64", 0)]` | 0.88 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Float32", 0)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Float64", 0)]` | 0.88 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Int64", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Int8", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Missing, BigFloat}", 1)]` | 1.00 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Missing, BigInt}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Missing, Bool}", 1)]` | 1.02 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Missing, ComplexF64}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Missing, Float32}", 1)]` | 1.01 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Missing, Float64}", 1)]` | 0.97 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Missing, Int64}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Missing, Int8}", 1)]` | 1.02 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Nothing, BigFloat}", 0)]` | 0.94 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Nothing, BigInt}", 0)]` | 0.91 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Nothing, Bool}", 0)]` | 0.90 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Nothing, ComplexF64}", 0)]` | 0.90 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Nothing, Float32}", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Nothing, Float64}", 0)]` | 0.89 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Nothing, Int64}", 0)]` | 0.88 (5%) :white_check_mark: | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "keys", "Union{Nothing, Int8}", 0)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("skipmissing", "perf_sumskipmissing", "Union{Nothing, Int64}", 0)]` | 0.83 (5%) :white_check_mark: | 1.00 (1%)  |
| `["union", "array", ("sort", "BigFloat", 0)]` | 1.01 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("sort", "BigInt", 0)]` | 0.98 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("sort", "Bool", 0)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("sort", "Float32", 0)]` | 0.98 (5%)  | 1.03 (1%) :x: |
| `["union", "array", ("sort", "Float64", 0)]` | 0.99 (5%)  | 1.03 (1%) :x: |
| `["union", "array", ("sort", "Int64", 0)]` | 0.99 (5%)  | 1.03 (1%) :x: |
| `["union", "array", ("sort", "Int8", 0)]` | 0.95 (5%)  | 1.01 (1%) :x: |
| `["union", "array", ("sort", "Union{Missing, BigInt}", 1)]` | 1.00 (5%)  | 1.08 (1%) :x: |
| `["union", "array", ("sort", "Union{Missing, Bool}", 1)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("sort", "Union{Missing, Float32}", 1)]` | 0.99 (5%)  | 1.14 (1%) :x: |
| `["union", "array", ("sort", "Union{Missing, Float64}", 1)]` | 0.99 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("sort", "Union{Missing, Int64}", 1)]` | 1.00 (5%)  | 1.07 (1%) :x: |
| `["union", "array", ("sort", "Union{Missing, Int8}", 1)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("sort", "Union{Nothing, BigFloat}", 0)]` | 1.02 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("sort", "Union{Nothing, BigInt}", 0)]` | 0.97 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("sort", "Union{Nothing, Bool}", 0)]` | 1.00 (5%)  | 1.02 (1%) :x: |
| `["union", "array", ("sort", "Union{Nothing, Float32}", 0)]` | 0.99 (5%)  | 1.15 (1%) :x: |
| `["union", "array", ("sort", "Union{Nothing, Int8}", 0)]` | 1.01 (5%)  | 1.02 (1%) :x: |

## Benchmark Group List

Here's a list of all the benchmark groups executed by this job:

- `["alloc"]`
- `["array", "accumulate"]`
- `["array", "any/all"]`
- `["array", "bool"]`
- `["array", "cat"]`
- `["array", "comprehension"]`
- `["array", "convert"]`
- `["array", "equality"]`
- `["array", "growth"]`
- `["array", "index"]`
- `["array", "reductions"]`
- `["array", "reverse"]`
- `["array", "setindex!"]`
- `["array", "subarray"]`
- `["broadcast"]`
- `["broadcast", "dotop"]`
- `["broadcast", "fusion"]`
- `["broadcast", "mix_scalar_tuple"]`
- `["broadcast", "sparse"]`
- `["broadcast", "typeargs"]`
- `["collection", "deletion"]`
- `["collection", "initialization"]`
- `["collection", "iteration"]`
- `["collection", "optimizations"]`
- `["collection", "queries & updates"]`
- `["collection", "set operations"]`
- `["dates", "accessor"]`
- `["dates", "arithmetic"]`
- `["dates", "construction"]`
- `["dates", "conversion"]`
- `["dates", "parse"]`
- `["dates", "query"]`
- `["dates", "string"]`
- `["find", "findall"]`
- `["find", "findnext"]`
- `["find", "findprev"]`
- `["frontend"]`
- `["globals"]`
- `["inference", "abstract interpretation"]`
- `["inference", "allinference"]`
- `["inference", "optimization"]`
- `["io", "array_limit"]`
- `["io", "read"]`
- `["io", "serialization"]`
- `["io"]`
- `["linalg", "arithmetic"]`
- `["linalg", "blas"]`
- `["linalg", "factorization"]`
- `["linalg"]`
- `["micro"]`
- `["misc"]`
- `["misc", "23042"]`
- `["misc", "afoldl"]`
- `["misc", "allocation elision view"]`
- `["misc", "bitshift"]`
- `["misc", "foldl"]`
- `["misc", "issue 12165"]`
- `["misc", "iterators"]`
- `["misc", "julia"]`
- `["misc", "parse"]`
- `["misc", "repeat"]`
- `["misc", "splatting"]`
- `["problem", "chaosgame"]`
- `["problem", "fem"]`
- `["problem", "go"]`
- `["problem", "grigoriadis khachiyan"]`
- `["problem", "imdb"]`
- `["problem", "json"]`
- `["problem", "laplacian"]`
- `["problem", "monte carlo"]`
- `["problem", "raytrace"]`
- `["problem", "seismic"]`
- `["problem", "simplex"]`
- `["problem", "spellcheck"]`
- `["problem", "stockcorr"]`
- `["problem", "ziggurat"]`
- `["random", "collections"]`
- `["random", "randstring"]`
- `["random", "ranges"]`
- `["random", "sequences"]`
- `["random", "types"]`
- `["scalar", "acos"]`
- `["scalar", "acosh"]`
- `["scalar", "arithmetic"]`
- `["scalar", "asin"]`
- `["scalar", "asinh"]`
- `["scalar", "atan"]`
- `["scalar", "atan2"]`
- `["scalar", "atanh"]`
- `["scalar", "cbrt"]`
- `["scalar", "cos"]`
- `["scalar", "cosh"]`
- `["scalar", "exp2"]`
- `["scalar", "expm1"]`
- `["scalar", "fastmath"]`
- `["scalar", "floatexp"]`
- `["scalar", "intfuncs"]`
- `["scalar", "iteration"]`
- `["scalar", "mod2pi"]`
- `["scalar", "predicate"]`
- `["scalar", "rem_pio2"]`
- `["scalar", "sin"]`
- `["scalar", "sincos"]`
- `["scalar", "sinh"]`
- `["scalar", "tan"]`
- `["scalar", "tanh"]`
- `["shootout"]`
- `["simd"]`
- `["sort", "insertionsort"]`
- `["sort", "issorted"]`
- `["sort", "issues"]`
- `["sort", "length = 10"]`
- `["sort", "length = 100"]`
- `["sort", "length = 1000"]`
- `["sort", "length = 10000"]`
- `["sort", "length = 3"]`
- `["sort", "length = 30"]`
- `["sort", "mergesort"]`
- `["sort", "quicksort"]`
- `["sparse", "arithmetic"]`
- `["sparse", "constructors"]`
- `["sparse", "index"]`
- `["sparse", "matmul"]`
- `["sparse", "sparse matvec"]`
- `["sparse", "sparse solves"]`
- `["sparse", "transpose"]`
- `["string", "==(::AbstractString, ::AbstractString)"]`
- `["string", "==(::SubString, ::String)"]`
- `["string", "findfirst"]`
- `["string"]`
- `["string", "readuntil"]`
- `["string", "repeat"]`
- `["tuple", "index"]`
- `["tuple", "linear algebra"]`
- `["tuple", "misc"]`
- `["tuple", "reduction"]`
- `["union", "array"]`

## Version Info

#### Primary Build

```
Julia Version 1.15.0-DEV.1267
Build Info:
  Commit 8c18ddbe4c (2026-12-12 02:20 UTC)
  GC: Built with stock GC
  Base Sysimage: native (x86_64-linux-gnu)
  Matched Sysimage: native
Platform Info:
  OS: Linux (x86_64-unknown-linux-gnu)
      Ubuntu 22.04.5 LTS
  uname: Linux 5.15.0-203-generic #213-Ubuntu SMP Fri Oct 23 13:21:06 UTC 2026 x86_64 x86_64
  CPU: Intel(R) Xeon(R) CPU E3-1241 v3 @ 3.50GHz (haswell):
              speed         user         nice          sys         idle          irq
       #1  3499 MHz      14659 s         54 s       3165 s    2111294 s          0 s  
       #2  3500 MHz     372029 s          1 s       8423 s    1751349 s          0 s  
       #3  3499 MHz      11080 s          0 s       1297 s    2119127 s          0 s  
       #4  3500 MHz      11554 s          0 s       1342 s    2118812 s          0 s  
       #5  3502 MHz       9568 s          0 s       1342 s    2119084 s          0 s  
       #6  3502 MHz      10749 s          1 s       1245 s    2109902 s          0 s  
       #7  3503 MHz      11395 s          0 s       1262 s    2117946 s          0 s  
       #8  3503 MHz      11011 s          0 s       1307 s    2119146 s          0 s  
  Memory: 31.301 GiB (22.594 GiB free)
  Uptime: 2.13330663e6 sec
  Load Avg:  1.24  1.05  1.02
  WORD_SIZE: 64
  LLVM: libLLVM-23.1.4 (ORCJIT, haswell)
Threads: 1 default, 1 interactive, 1 GC (on 8 virtual cores)

```

#### Nanosoldier
Nanosoldier commit: [`a31ca97`](https://github.com/JuliaCI/Nanosoldier.jl/commit/a31ca97d24f0e880a5d3b4ba999344a5fffb696f)
