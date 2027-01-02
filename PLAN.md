# Plan: Anoprsst 2.0

Ship a NaN hotfix, build tests and a fast benchmark, make every algorithm memory-safe, and only then tune for speed.

## Decisions

- **Goal:** the fastest generic pure-C# sort. Research comes second, package stability third, and SIMD for primitives fourth: worth considering, but after the basics.
- **Runtime:** latest stable .NET only (currently 11). No backward compatibility.
- **Safety:** no ordering may corrupt memory, however inconsistent. If a comparer throws, the caller gets the exception and the contents are unspecified.
- **API:** `Sort()` stays parallel by default. Add `SerialSort()`, which never leaves the calling thread. Like `Sort()`, it promises no particular algorithm, so the implementation can change freely.
- **Tuning priority:** small structs with cheap compares, and objects sorted by field.

## Evidence (January 2027)

Rough probes on a busy Ryzen 9 7950X, using a throwaway copy of the library. Treat the numbers as indicative.

Problems found:

- **NaN corrupts memory.** `DoubleOrdering` and `FloatOrdering` say `NaN < NaN`, so the partition runs off the span. A single NaN in a `double` span was enough to crash with `AccessViolationException`; `float` uses the same expression but was not run.
- **Worst case is quadratic.** An adversarial comparer needed 71M compares for 20k items; 100k items overflowed the stack.
- **A comparer that throws in a parallel sort kills the process.**
- **Huge arrays may hang.** `AltTopDownMergeSort` and `BottomUpMergeSort` appear to loop forever above roughly 1.1-1.3 billion small elements, because a size counter overflows. Found by reading, not run.
- **No tests, no CI,** and the benchmarks use only random data.

`Span.Sort` with a struct comparer, time relative to `QuickSort` (random ints, higher is better for us):

| n | .NET 10 | .NET 11 |
|---|---|---|
| 32 | 3.07 | 1.46 |
| 1,000 | 2.27 | 1.19 |
| 100,000 | 2.36 | 1.14 |

Naive branchless Lomuto prototype, time relative to `QuickSort` (random data, .NET 10 for `int` and .NET 11 for the rest, lower is better):

| Element | n=1,000 | n=20,000 | Largest n tested |
|---|---|---|---|
| `int` | 0.66 | 0.61 | 0.57 (1M) |
| 16-byte key + index | 1.11 | 1.15 | 1.20 (300k) |
| Object, by field | 1.24 | 1.29 | 1.63 (300k) |
| 64-byte struct | 1.34 | 1.71 | 1.87 (300k) |

Branchless is therefore not a general win; the partition scheme has to be chosen per element type.

Benchmark noise over 10 separate runs at 39-86% CPU load: raw ns/item had a standard deviation of 5-14%. Ratios to a sort timed alongside had 0.5-7%, best when the two sorts behave alike. The old full benchmark run took an estimated 110 minutes.

## Stage 0: Hotfix 1.1.3

- Fix `NaN` in the `double` and `float` orderings, matching `Array.Sort` (NaN first).
- Add a regression test and keep the current targets. Not yet checked: whether those targets still build.

## Stage 1: Tests and cleanup

- **Retarget and prune:** move to .NET 11 and drop the three compatibility packages. Move dual-pivot and the spare merge sorts to a lab project, preferred over `#ifdef` because tests then run exactly what ships. More than one stable or unstable sort may ship while its merits are unclear.
- **Data generators shared by tests and benchmarks:** random, sorted, reversed, all equal, few distinct, Zipf, sawtooth, organ pipe, sorted with a random tail, NaN-laden, and McIlroy's quicksort killer.
- **Correctness tests:** every arrangement of small arrays; lengths around each threshold; elements that carry an identity, replacing the hash checksum; stability of the merge sort.
- **Hostile tests:** inconsistent orderings modelled on Rust's ten, and a throw at every comparison index, serial and parallel. Guard zones around the data, plus no-access memory pages to catch stray reads.
- **Internal thresholds:** let tests shrink them so small arrays reach every code path.
- **CI:** x64 and ARM64, correctness only.

The hostile tests should fail at first; stage 3 makes them pass.

## Stage 2: Fast benchmark (can overlap stage 1)

- **One harness, two tiers:** about 30 s for the priority cases, about 10 min for the broad matrix. Replaces both current benchmark projects.
- **Stored results:** raw ns/item per machine, commit and runtime, plus the raw time of a frozen reference sort and the CPU load. Ratios are only for interpreting runs on a busy machine.
- **Live A/B:** interleave the working tree with any git ref, for close calls or a new machine.
- **Comparison counts:** store these too. They are noise-free and comparable across machines.
- **Always include `Span.Sort`** with a struct comparer, the real competitor on .NET 11.

## Stage 3: Safe by construction

- **Invariant to document at each unsafe block:** bounds never depend on what the comparer returns. From reading the code, insertion sort and merging already satisfy this; the Hoare partition does not.
- **Hoare partition:** add bounds checks to the scan loops and measure the cost.
- **Worst case:** recurse into the smaller side, and add a depth limit with a heapsort fallback. The fallback may slip if it gets in the way; the stack overflow fix should not.
- **Parallel:** catch the first exception, always signal completion, and rethrow on the calling thread.
- **Huge arrays:** fix the size-counter overflow in the merge sorts.
- **No checked-pointer wrapper for now.** Add one only if the tests prove insufficient.

## Stage 4: Speed, one experiment at a time

1. Choose the partition per type: branchless for primitives, and find out why 16-byte structs lose.
2. Reduce write-barrier and cache-miss costs for objects.
3. Use better small sorts and retune the thresholds.
4. Group equal elements, and detect sorted or reversed input.
5. Retune the parallel thresholds after the serial changes.

Proposed adoption rule: at least 5% faster on a priority workload, no priority case more than 2% slower, confirmed by live A/B. Benchmark on a Mac by hand before finalising per-type choices.

## Stage 5: Release 2.0

Rewrite the README's performance claims, which date from .NET Core 2.2, and publish fresh results.

## Lab backlog (no commitment)

- **SIMD for primitives with built-in orderings.** `typeof(TOrder)` checks are resolved at JIT time for struct orderings, so dispatch is free and custom orderings are unaffected. The cost is per-architecture code (AVX2, AVX-512, ARM) and NaN handling. Start with `int` on one architecture.
- **SIMD for custom orderings,** if that works out: an optional interface that exposes a primitive sort key. A plain `LessThan` is opaque, so it can't be vectorised.
- Parallel partitioning or samplesort, a driftsort-style stable sort, and string-specific work.

## Main risk

.NET keeps closing the gap. If stage 4 can't clearly beat `Span.Sort` on small structs and objects, treat the project as a research playground instead.

## Sources

- [sort-research-rs](https://github.com/Voultapher/sort-research-rs), with its [sort safety](https://github.com/Voultapher/sort-research-rs/blob/main/writeup/sort_safety/text.md), [ipnsort](https://github.com/Voultapher/sort-research-rs/blob/main/writeup/ipnsort_introduction/text.md) and [driftsort](https://github.com/Voultapher/sort-research-rs/blob/main/writeup/driftsort_introduction/text.md) write-ups
- [pdqsort](https://github.com/orlp/pdqsort), [IPS4o](https://arxiv.org/abs/2009.13569), [quadsort](https://github.com/scandum/quadsort), [vqsort](https://arxiv.org/abs/2205.05982)
- [C# memory safety](https://devblogs.microsoft.com/dotnet/improving-csharp-memory-safety/)
