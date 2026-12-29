# Limitations

## What This Benchmark Does *Not* Deliver

### Plain C Loops

The read, write, and copy loops are plain C, compiled with `-O3` for the
baseline instruction set of each architecture (`-march=x86-64` or
`-mcpu=generic+crc`, set in the [`Makefile`](../Makefile)). One binary
therefore runs on every CPU of the architecture.

The loops contain no hand-written SIMD (Single Instruction, Multiple Data)
code and no non-temporal stores. Every server type runs the same portable
code, so the results show the bandwidth of that code, not of loops tuned for
one CPU.

### Container Limits

The tool reads the CPU count and the RAM size of the host, not the limits of
the container. Docker's `--cpus` and `--memory` options do not change the
thread count, the [sweep limit](./workloads.md#buffer-sizes), or the
[memory guard](#memory-guard).

### Bandwidth Unit

The code divides bytes by 1,048,576, so `bandwidth_mb_s` is in MiB/s. The
column name, the usage text, and the label in [Spare Cores
Navigator](https://docs.sparecores.com/overview) call it MB/s. The `-R` table
divides the MiB/s value by 1,000 for each larger label, so a value shown as
"GB/s" is in units of 1,000 MiB/s.

The `size_kb` column is in KiB (bytes divided by 1,024).

## Scope Decisions

### Cache Detection

The sweep follows the caches that `hwloc` (Portable Hardware Locality)
reports, so its sizes are only as good as that detection:

- The L3 size is that of the first L3 cache object, which is one shared L3
  cache. On a server with several L3 caches, the largest sweep size, 4 × L3, is
  four times one of them, not four times their total. With `-v`, stderr labels
  the size "(per core)", which it is not.
- When `hwloc` finds no caches, the sizes follow the defaults of 32 KiB,
  256 KiB, and 8 MiB instead of the real caches. In
  [production](./usage.md#production-setup), this happens on some Arm server
  types. The log does not mark the fallback: it prints the defaults as detected
  sizes.

See [Cache Detection](./workloads.md#cache-detection) for examples.

### Aggregate Bandwidth

Each thread has its own buffer, and the bandwidth is the total bytes of all
threads divided by the time of the slowest thread. It is not a sum of
per-thread bandwidths, and this benchmark reports no per-thread or per-node
value. Copy counts the buffer size once, as `bw_mem` does.

### Thread Placement

The bandwidth threads run under the OpenMP `proc_bind(spread)` clause, but in
the image the clause takes effect only when `OMP_PROC_BIND` or `OMP_PLACES` is
set. The image sets neither, so in a default run no bandwidth thread is bound
to a CPU, and the scheduler can move the threads during a measurement. The
following points describe what the code does and does not control:

- Setting `OMP_PROC_BIND` to a value other than `false`, or setting `OMP_PLACES`
  without `OMP_PROC_BIND=false`, turns binding on, and the `spread` clause then
  sets the policy; see [Environment Variables](./usage.md#environment-variables).
- `OMP_NUM_THREADS` has no effect on the bandwidth operations, although the
  usage text of the tool lists it.
- The map of CPUs to NUMA (Non-Uniform Memory Access) nodes that `-v` prints
  is not used to place threads.
- The latency test pins the main thread to CPU 0 and does not restore its
  affinity, so OpenMP thread 0 stays on CPU 0 in the bandwidth measurements
  that follow.
- With `-a`, the thread count rises again in every bandwidth measurement, and
  the new threads inherit that pinning. After the first latency test, nearly
  all threads run on CPU 0, and the bandwidths are far too low. To avoid this,
  set `OMP_PROC_BIND=true`, or skip the latency test with
  `-o read -o write -o copy`.

## Design Constraints

### Memory Guard

The membench memory guard lowers the thread count at sizes where the buffers of
all threads would exceed a quarter of the RAM. It stops at one thread, whose
buffers can still exceed that; see
[Memory Guard](./workloads.md#memory-guard). Rows of one run can therefore
have different `threads` values, and their bandwidths are not directly
comparable. Compare the `threads` column before comparing bandwidths at large
sizes.

### Latency Sampling

The latency test has the following constraints:

- Sampling stops at 21 samples regardless of the CV (Coefficient of
  Variation), so a row with 21 samples can have a CV above the 5% target. For
  example, the 16,384 KiB row of an AWS (Amazon Web Services)
  [`c8g.medium`](https://sparecores.com/server/aws/c8g.medium) run reports 24.76
  ns with a standard deviation of 4.03 ns, about 16% of the median ([recorded
  output](https://github.com/SpareCores/sc-inspector-data/blob/a6729338aab590696ffebf197d8897e579a4968f/data/aws/c8g.medium/0/membench/stdout)).
- The CV is the standard deviation divided by the mean of the samples, while
  `latency_ns` is their median. The CSV has neither the mean nor the CV, so
  the CV cannot be recomputed exactly from the output.
- The chain is capped at 2 GiB or a quarter of the RAM, whichever is smaller,
  but `size_kb` still shows the size of the sweep. The default sweep ends at
  4 × L3, so the cap matters mainly with `-f`.
- Latency is measured once per size, on CPU 0 only.

### Huge Pages Scope

With `libnuma` available, as in the image, multi-thread bandwidth buffers
come from `numa_alloc_onnode`, which ignores `-H`. The option then changes only
the latency rows and the bandwidth rows whose `threads` value is 1. A bandwidth
run uses one thread in the following cases:

- on a server with 1 vCPU
- with `-p 1`
- in the first step of `-a`
- when the memory guard halves the thread count down to 1

When the host's THP (Transparent Huge Pages) mode is `always`, the kernel can
back any large buffer with huge pages, with or without `-H`.

The image is built without `libhugetlbfs`, so the huge page size comes from
`/proc/meminfo`.

### Time Limit and Exit Code

The `-t` limit is soft: it is checked only after each measurement ends, so a
run can pass it by the length of one measurement. It is ignored with `-s`.
The tool handles no signals.

The exit code does not show whether the CSV is complete. A run that finishes
exits with 0, even when it dropped a measurement. In the image, a run stopped
with Ctrl-C or `docker stop` also exits with 0. A run that is killed because the
memory runs out exits with a non-zero code.

An unknown option, an option without its value, an unknown `-o` value, or a
`-p`, `-s`, or `-t` value out of range exits with 1 before measuring. A value
with trailing text runs with its leading number, and a mistyped `-t abc` runs
with no time limit; see [Options](./usage.md#options).

A measurement prints a row only when its buffers can be allocated. A failed
latency allocation is always logged, and a failed bandwidth allocation with
more than one thread only with `-v`. A failed one-thread bandwidth allocation
is never logged, even with `-vv`; one-thread runs happen with `-p 1`, on a
host with one vCPU, in the first step of `-a`, and when the memory guard
reduces a run to one thread.

To find a dropped measurement, run with `-v` and compare the output with the
log. The `Testing N buffer sizes` line gives the number of sizes, and the
`Cache` line gives the cache sizes from which the table in
[Buffer Sizes](./workloads.md#buffer-sizes) derives them. A size with fewer
rows than the operations selected (four by default), or fewer sizes than the
`Testing N buffer sizes` line announces, marks a dropped measurement, a stop at
the `-t` limit, which the log reports as `Time limit reached`, or a run that was
stopped or killed, whose log has no `Total runtime` line.

### Older Production Results

Production results from versions before [1.2.2](../CHANGELOG.md#122-man-page)
are published next to those of 1.2.2, with the version recorded in the
`version` field of the run's `meta.json`. Version
[1.0.3](../CHANGELOG.md#103-multi-platform-and-new-latency-benchmark) changed
the latency method, and [1.1.0](../CHANGELOG.md#110-openmp) moved the bandwidth
operations to OpenMP.

We plan to rerun the server types that have older results, with no date set
yet. Until then, check the version of each result before comparing two server
types.
