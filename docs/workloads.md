# Workloads

## Buffer Sizes

Every size is the buffer size of *one* thread, so the memory in use is
`size_kb` × `threads`, and twice that for copy, which needs a source and
a destination buffer. For example, at 1 MiB with four threads, read and write
use 4 MiB in total, and copy uses 8 MiB.

The default membench size sweep derives the following sizes from the detected
CPU cache sizes, L1d, L2, and L3 ([`membench.c`](../membench.c), `get_sizes`):

| Size | What it shows |
| --- | --- |
| L1d / 2 | The L1d cache |
| 2 × L1d | The transition from L1d to L2 |
| L2 / 2 | The L2 cache |
| L2 | The L2 boundary |
| 2 × L2 | The transition from L2 to L3 |
| L3 / 4 | The L3 cache; tested only if L3 is larger than 4 × L2 |
| L3 / 2 | The L3 cache |
| L3 | The transition from L3 to RAM |
| 2 × L3 | RAM |
| 4 × L3 | RAM |

These labels describe the latency rows and the one-thread bandwidth rows.
A bandwidth row with more threads uses more memory in total, so with many
threads it reaches RAM at a smaller per-thread size than the table shows.

Each size is rounded to the nearest power of 2. A size is kept only if it is
larger than the previous one and at most the sweep limit, which is half of
the RAM divided by the thread count.

Most [production runs](./usage.md#production-setup) test all 10 sizes.

The following options change the sizes:

- `-f` adds 512 MiB, 1 GiB, and each further doubling up to the sweep limit,
  with at most 18 sizes in total.
- `-s SIZE_KB` replaces the sweep with one size.

The sizes are tested in ascending order, and each size runs read, write,
copy, and latency in that order.

### Cache Detection

The cache sizes come from `hwloc` (Portable Hardware Locality): the first L1d,
L2, and L3 cache object it reports. The L3 size is therefore the size of one
shared L3 cache (one die or socket), not a per-core share and not the total.
When a server has several L3 caches, `-v` prints a note with their count.

For example, an AWS (Amazon Web Services)
[`m7i.48xlarge`](https://sparecores.com/server/aws/m7i.48xlarge) server has two
L3 caches, the first of 105 MiB, and its sweep ends at 512 MiB per thread. An
AWS [`c8a.metal-48xl`](https://sparecores.com/server/aws/c8a.metal-48xl) server
has 24 L3 caches of 32 MiB each, and its sweep ends at 128 MiB per thread, four
times one of them ([recorded
output](https://github.com/SpareCores/sc-inspector-data/blob/a6729338aab590696ffebf197d8897e579a4968f/data/aws/c8a.metal-48xl/0/membench/stdout)).

If `hwloc` reports no caches, the sizes fall back to the following defaults:
32 KiB for L1d, 256 KiB for L2, and 8 MiB for L3. The sweep then runs from
16 KiB up to 32 MiB, regardless of the real cache sizes. In production, this
happens on some Arm server types with Ampere CPUs, such as Hetzner Cloud
[`cax11`](https://sparecores.com/server/hcloud/cax11)
([recorded log](https://github.com/SpareCores/sc-inspector-data/blob/a6729338aab590696ffebf197d8897e579a4968f/data/hcloud/cax11/0/membench/stderr)).

The defaults apply per level ([`membench.c`](../membench.c), `use_defaults`):
when only the L3 size is missing, the L3 size becomes 8 MiB and the other sizes
stay as detected.

A binary built without `hwloc` reads the caches of `cpu0` from
`/sys/devices/system/cpu/` on Linux and from `sysctl` on macOS and BSD
(Berkeley Software Distribution). The image is built with `hwloc`.

## Threads and Memory Placement

The read, write, and copy operations share the following method
([`membench.c`](../membench.c), `run_benchmark_omp` and `find_best_config`).

### Thread Count

By default, the thread count is the number of online CPUs.
The `-p` option fixes it, and `-a` tries 1, 2, 4, and so on up to the CPU
count and keeps the count with the highest bandwidth. The CPU count and the
RAM size are those of the host; see
[Container Limits](./limitations.md#container-limits).

### Memory Guard

The membench memory guard halves the thread count until the size times the
thread count (times two for copy) is at most a quarter of the RAM, but not
below one thread. With `-a`, thread counts that would exceed it are skipped,
and when every count is skipped, the run uses one thread. At one thread, the
buffers are not checked against the quarter of the RAM, so they can exceed
it: with `-s`, which has no sweep limit, with a thread count of 1 (`-p 1` or one
vCPU), or for copy with a thread count of 2 or 3. The guard is stricter than the
[sweep limit](#buffer-sizes), so a size between the two stays in the sweep and
runs on fewer threads. For example, on
[`m7i.48xlarge`](https://sparecores.com/server/aws/m7i.48xlarge), copy at 512
MiB ran on 96 of the 192 threads ([recorded
output](https://github.com/SpareCores/sc-inspector-data/blob/a6729338aab590696ffebf197d8897e579a4968f/data/aws/m7i.48xlarge/0/membench/stdout)).
The `threads` column shows the count each row used.

### Placement

The threads run in an OpenMP parallel region with the
`proc_bind(spread)` clause, which in the image binds them only when
`OMP_PROC_BIND` or `OMP_PLACES` is set; see
[Thread Placement](./limitations.md#thread-placement).
Each thread allocates its own buffer inside that region and writes to all of
it before the measurement. With `libnuma` available, as in the image, the
buffer is allocated on the NUMA (Non-Uniform Memory Access) node of the CPU
that the thread is on at that moment.

With binding on, the `spread` policy is meant to distribute the threads evenly
across the NUMA nodes and physical cores, so that every memory controller is
used and the scheduler does not move threads between cores. The NUMA-local
buffers then avoid cross-node accesses and page migrations during the
measurement. In a default run, without binding, the scheduler can move a
thread after it has allocated its buffer, so the buffer is not guaranteed to
stay local. Because no
two threads share a buffer, they do not contend for the same cache lines. On
a single-node host, the NUMA allocation does not change where the memory is.

### Calibration

One warmup read and one timed single-thread pass on the buffer of thread 0 set
the iteration count (the number of passes over the buffer) so that the passes
would take about 0.25 seconds on one thread. The count is kept between 3 and
10,000,000 iterations. All threads then run that count.

### Tries

Each measurement runs once as a discarded warmup, then `-r` times
(default: 3), and the highest bandwidth is kept. The warmup lets the CPU
frequency ramp up. Every try allocates its buffers again.

### Bandwidth

The reported value is `bandwidth_mb_s` = (`size_kb` × `threads` × `iterations` /
1,024) / `elapsed_s`, where `elapsed_s` is the time of the slowest thread. It is
the aggregate of all threads, not a per-thread value; see
[Aggregate Bandwidth](./limitations.md#aggregate-bandwidth) for what that means
and [Bandwidth Unit](./limitations.md#bandwidth-unit) for its unit.

The loops are plain C, built with `-O3` for the baseline instruction set of
the architecture; see [Plain C Loops](./limitations.md#plain-c-loops).

## Read

Every thread reads all 64-bit words of its buffer and combines them with `XOR`
into eight independent accumulators, 256 bytes per unrolled loop step
([`membench.c`](../membench.c), `mem_read`).

## Write

Every thread stores one 64-bit pattern to all words of its buffer
([`membench.c`](../membench.c), `mem_write`).

## Copy

Every thread copies all 64-bit words of its source buffer to its destination
buffer ([`membench.c`](../membench.c), `mem_copy`). The bandwidth
counts the buffer size once per iteration, as `bw_mem` does, not the bytes read
plus the bytes written. Because each iteration both
reads and writes the buffer size, copy bandwidth is typically lower than read
or write bandwidth.

## Latency

The latency test measures the time of one dependent load by pointer chasing,
based on `ram_bench` by Emil Ernerfeldt ([`membench.c`](../membench.c),
`measure_latency_stats`), as follows:

1. Pin the thread to CPU 0, so that the scheduler cannot move it during the
   measurement. On a host with more than one NUMA node, bind the memory to
   the node of CPU 0.
2. Fill a buffer of the current size with at least 64 nodes of 16 bytes
   (`LatencyNode`), each holding a payload and a pointer to the next node.
3. Link the nodes in random order into one cycle that visits every node, so
   that hardware prefetchers cannot predict the next address.
4. Traverse the chain once as a warmup, and once more to calibrate how many
   traversals (1 to 10,000) fill a sample of about 0.1 seconds. For large
   buffers, one traversal already takes longer.
5. Take timed samples until their CV (Coefficient of Variation) is below 5%
   after at least 7 samples, or until 21 samples are taken.
6. Report the median of the samples in nanoseconds per access, with their
   standard deviation and count.

The result is the latency of the memory level that holds the chain: the L1d,
L2, or L3 cache while the chain fits in it, and RAM at sizes beyond the L3
cache. Latency runs on one thread and is measured once per size. Apart from
the warmup traversal in step 4, it has no discarded warmup try, unlike the
bandwidth operations, and `-r` does not apply. The order of the nodes differs
between runs because the shuffle is seeded from the time.

The chain is capped at 2 GiB or a quarter of the RAM, whichever is smaller, and
the row still prints the size of the sweep; see
[Latency Sampling](./limitations.md#latency-sampling). The output does not mark
a capped row: a row is capped when `size_kb` exceeds 2 GiB or a quarter of the
RAM. The 2 GiB cap is set to exceed the largest L3 caches, which pass 1 GiB on
some CPUs, so that the chain can still reach RAM. The thread stays pinned to
CPU 0 after the test; see [Thread Placement](./limitations.md#thread-placement).

## Huge Pages

With `-H`, a buffer of at least twice the huge page size is allocated in the
following order:

1. explicit huge pages (`MAP_HUGETLB`)
2. THP (Transparent Huge Pages), requested with `MADV_HUGEPAGE`
3. regular pages

The tool requests no huge pages for smaller buffers. In the image, the huge page
size is read from `Hugepagesize` in `/proc/meminfo`, and is 2 MiB if that fails,
which makes the threshold 4 MiB. A binary built with `libhugetlbfs` asks
that library for the size first.

THP takes effect only when the host's THP mode is `madvise` or `always`, and
the tool does not check it. To use explicit huge pages, see
[Explicit Huge Pages](./usage.md#explicit-huge-pages).

In the image, `-H` covers the latency chain and bandwidth rows whose
`threads` value is 1. Bandwidth rows with more threads allocate their buffers
through `libnuma`, which bypasses the huge page path; see
[Huge Pages Scope](./limitations.md#huge-pages-scope).

Huge pages matter most for latency: the random accesses of the pointer chase
miss the TLB (Translation Lookaside Buffer) far more often with regular
pages. Production passes `-H`. Earlier measurements with and without it are
in the changelog, under
[Huge Pages and Latency](../CHANGELOG.md#huge-pages-and-latency).

## Comparison With LMbench

The bandwidth and latency tests follow
[`bw_mem`](https://github.com/SpareCores/sc-images/blob/main/images/benchmark/docs/bw-mem.md)
and `lat_mem_rd` of LMbench, with the following differences:

| Aspect | `membench` | LMbench |
| --- | --- | --- |
| Parallelism | OpenMP threads, one buffer each | Processes (`fork`), one buffer each |
| Size reported | Per-thread buffer size | Per-process buffer size |
| Read | All of the data (`read`) | `rd` reads every fourth word, 25% of the buffer; `frd` reads all |
| Operations | All in one run; `-o` selects | One invocation per operation, such as `bw_mem 64m rd` and `bw_mem 64m wr` |
| Output | CSV on stdout | Text on stderr |
| Huge pages | `-H` | Never requested |
| Latency chain | 16-byte nodes (payload and pointer) in random order, visiting all nodes | 8-byte pointers at a fixed backward stride, 64 bytes by default on 64-bit |
| Latency result | Median of 7 to 21 samples, with standard deviation and count | Minimum of several tries, in ns per load, with no spread |
| Pinning | Latency on CPU 0, with NUMA-local memory; bandwidth threads only when `OMP_PROC_BIND` or `OMP_PLACES` is set | None |

Both report copy as the buffer size divided by the time.

Both latency tests use dependent loads. A fixed
stride can be detected by stride prefetchers: the
[`lat_mem_rd` man page](https://github.com/intel/lmbench/blob/master/doc/lat_mem_rd.8)
calls the test "vulnerable to smart, stride-sensitive cache prefetching
policies".
The random order of the `membench` chain avoids that.
