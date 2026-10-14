# ECSE 4320/6320 class-wide projects: SIMD, memory and SSD

This report explains what we measured and what we found, in plain terms, and ties each result to the course slides. Slide references look like (Thread 1-2-1, p. 8), meaning the deck and the PDF page.

We followed the "engineering loop" from the Introduction deck (p. 7): pick a workload, measure, find the bottleneck, try a change, and measure again. Before each round of measurements we wrote down what we expected (`HYPOTHESES.md` files), so we could tell when we were wrong.

Most numbers below come from an AMD Ryzen 5 5500 desktop (6 cores, SATA SSD). An earlier round on an Intel laptop is kept separately. Detailed tables are in `sessions/ryzen-20261014/`, starting with the [main report](sessions/ryzen-20261014/REPORT.md). [OCTOBER-AUDIT.md](docs/OCTOBER-AUDIT.md) maps each rubric item to its evidence, and [AI-USE.md](docs/AI-USE.md) explains how AI tools were used.

## How we measured

- Each benchmark runs on one CPU core (core 0) so other programs disturb it as little as possible.
- Every result is checked for correctness before it is timed.
- Every test runs 3 to 5 times. We report the middle value (median) with the lowest and highest in brackets.
- We recorded the hardware, compiler and settings. The CPU's speed was not locked; a hardware counter showed it ran at about 4.2 GHz.

## Project 1: SIMD (doing several calculations with one instruction)

**Idea from class.** SIMD puts several numbers side by side in one wide register and processes them together. More lanes do not automatically mean the same amount of speedup (Thread 1-1-2, pp. 2-5).

**What we did.** We timed simple loops (`z = a·x + y`, multiply, dot product, a 3-point stencil) built three ways: plain one-at-a-time code, normal compiler optimization, and full AVX2 vectors (8 floats per instruction). We checked the compiler really used vector instructions: the instruction count dropped from about 7 to 0.85 per element.

**What we found.**

- **SIMD helps a lot when data is in cache, and very little when it comes from main memory.** AXPY was 4.6x faster in L1 cache but only 1.1x faster when the arrays lived in DRAM. In DRAM the CPU mostly sits waiting for data, which is the "processor is far ahead of memory" gap (Thread 1-2-1, p. 2).
- **The roofline shows why.** Our loops do very little math per byte loaded, so they sit on the sloped, memory-limited part of the roofline (Thread 1-2-2, p. 13). We measured about 16 GB/s from DRAM, against an estimated 135 GFLOP/s compute peak. [Our roofline plot](sessions/ryzen-20261014/ROOFLINE.md).
- **Data type:** float32 and int32 both fit 8 per register and ran at the same speed; float64 fits only 4 and was about half as fast in cache.
- **Stride:** skipping elements wastes most of each cache line, so by stride 4 the vector version lost its advantage (Thread 1-2-1, p. 11).

**Where SIMD did not help (negative cases).**

- The dot product adds numbers in a fixed order, so each addition waits for the previous one. It ran at the same speed in cache and in DRAM, about 3 cycles per add. That is a dependency limit, like the ones in Thread 1-1-1 (pp. 2-9), not a memory limit.
- A loop that reads `x[idx[i]]` ("gather") barely sped up. Forcing the hardware gather instruction made it slower than plain code.
- Our timer cost about 21 ns per call, which hid most of the speedup on tiny arrays. Timing in batches showed the real 3x gain ([details](project-1-simd/timer-overhead/README.md)).

## Project 2: Cache and memory

**Idea from class.** Caches work because programs reuse nearby data (locality). Each level is bigger but slower (Thread 1-2-1, pp. 3-4, 13), and performance depends on hit time, miss rate and miss penalty, which is the AMAT idea (p. 9).

**What we did.** To measure latency, we followed a chain of pointers through memory in random order. Each load depends on the previous one, so they cannot overlap. We grew the chain from 16 KiB to 128 MiB so it outgrew each cache level.

| Level | Data size | Time per load |
|---|---|---|
| L1 cache | 16 KiB | about 4 cycles (1 ns) |
| L2 cache | 256 KiB | about 13 cycles (3 ns) |
| L3 cache | 4 MiB | about 58 cycles (14 ns) |
| DRAM | 64 MiB | about 500 cycles (122 ns) |

The L1 number matches AMD's published 4 cycles, which also checks our timing method.

**What we found.**

- **Hardware counters confirmed the misses.** We read the CPU's miss counters: at 64 MiB almost every load missed to DRAM. A simple AMAT fit gave about 53 cycles for a hit and 470 cycles for a miss ([details](sessions/ryzen-20261014/COUNTERS.md)).
- **Address translation (TLB) costs time.** Every access needs its virtual address translated (Thread 1-2-1, p. 10). Spreading the same data over many more pages doubled the time per load (43 to 98 cycles) because the CPU had to look up page tables.
- **Huge pages helped, but only partly.** 2 MB pages instead of 4 KB pages reduce translation misses (Thread 1-3-2, p. 5; Thread 1-2-1, p. 12). They made DRAM-sized tests 8-12% faster. Part of the slowdown was cache conflicts, which bigger pages cannot fix (Thread 1-2-1, p. 8). [Details](sessions/ryzen-20261014/LARGE-PAGES.md).
- **More workers stop helping: the knee.** Adding background workers raised memory bandwidth until about 2 workers. After that, latency kept rising while bandwidth stayed flat (Thread 1-2-2, p. 10). Using Little's Law, L = λR (Thread 1-2-2, p. 9), each core keeps about 40 cache lines in flight. Past the knee, the extra requests just wait in line.

**Pitfalls and surprises.**

- A pointer chain in sequential order looked 30x faster than a random one, because the prefetcher guesses the next address. It does not measure real DRAM latency.
- Running a test while other apps were busy reversed one result. We reran it on an idle machine and kept both runs.
- Latency started rising a little before the L3 size (4-8 MiB instead of 16 MiB). We could not fully explain it and say so in the report.

## Project 3: SSD

**Idea from class.** Flash is slow per operation: a read takes about 50-100 µs and a write (program) 0.5-1 ms (Thread 1-2-3, p. 5). An SSD gets speed by working on many flash chips at once (p. 11) and by hiding flash's quirks with its controller (FTL), garbage collection and spare space (pp. 8-10, 14).

**What we did.** We used the `fio` tool with direct I/O, which skips Windows' file cache, on temporary test files that were deleted afterwards. We changed one thing at a time: block size, read/write mix and queue depth (how many requests are waiting at once).

**What we found.**

- **A single request:** a 4 KiB random read took about 168 µs, close to the flash read time on the slide plus the operating-system overhead (Thread 1-2-3, p. 12).
- **Queue depth shows the knee again.** More requests in flight let the SSD use more chips in parallel. Throughput rose from 6.9K to 63K operations per second by queue depth 64, then flattened while latency kept rising (Thread 1-2-2, p. 10). SATA can only hold 32 commands, so deeper queues just wait in Windows. Little's Law (L = λR) matched the queue depth up to 16.
- **Block size:** small blocks are limited by operations per second; large blocks hit the SATA limit of about 450-540 MB/s.
- **Mixing reads and writes** made reads wait behind slow writes, so a 50/50 mix was slower than either pure case.
- **Device state matters.** During a long 40 GiB write, speed kept switching between about 312 MB/s and 79 MB/s. The drive writes first into a fast SLC area (1 bit per cell, Thread 1-2-3, p. 4), then has to move that data into slower TLC cells. We logged the drive temperature (38-48 °C): the drive was fast even when hottest, so overheating was not the cause.

**Misleading setups.**

- Letting Windows cache the file made the SSD look either 0.6x or 5x as fast, depending on whether the file was already in RAM. Either way it measures memory, not the SSD. This is the "fast device ≠ fast end-to-end I/O" point (Thread 1-2-3, p. 12) and the extra copy in Thread 1-3-1 (p. 8).
- Compressible data made no difference on this drive.

## Optional: GPU

With data already on the GPU, the AXPY loop ran 14x faster than the CPU. Counting the copies over PCIe, the GPU was slower than the CPU, because copying took 94% of the time. This matches "the fastest data movement is the movement we avoid" (Thread 1-3-1, pp. 3, 11) and the GPU data-supply limits in Thread 1-1-3 (pp. 10-11).

## Limits

- Only 3 to 5 short runs per test, and the CPU speed was not locked.
- Only five hardware counters could be read at a time.
- The SSD tests used a small part of a partly full system drive, so long-term full-drive behavior was not measured.

## Reproduction

These commands regenerate every report from the saved data (Python 3, standard library only):

```text
python common/analyze_all.py
python project-1-simd/scripts/roofline.py --reuse
python common/finalize.py
python common/analyze-followup.py ryzen-20261014
python common/analyze-pmc.py ryzen-20261014
python project-1-simd/scripts/analyze_ext.py ryzen-20261014
python project-1-simd/scripts/roofline_measured.py ryzen-20261014
python project-1-simd/timer-overhead/run.py analyze
python project-2-memory/scripts/run_large_pages.py analyze ryzen-20261014
python common/analyze-ssd-extension.py ryzen-20261014
python project-1-simd/scripts/gpu_axpy.py analyze ryzen-20261014
python common/validate.py
python common/validate-followup.py ryzen-20261014
```

New measurements need Windows with GCC and fio installed; see the collection scripts in `common/` and each `project-*/scripts/` folder.
