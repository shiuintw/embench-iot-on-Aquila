# Embench-IoT on Aquila

Embench-IoT ported to run bare-metal on the [Aquila](https://github.com/eisl-nctu) RISC-V SoC
(RV32IMA, no FPU) by Cheng-Yu Hsu. All 19 benchmarks build. The benchmark sources (`src/`,
`support/`) are upstream's, unmodified; everything Aquila-specific is in `examples/riscv32/Aquila/`.
Based on upstream `09c2ed8` (2024-08-29).

## Build

```sh
export RISCV=/path/to/riscv-toolchain     # the Makefile runs $(RISCV)/bin/riscv32-unknown-elf-*
cd examples/riscv32/Aquila
make                    # all 19 benchmarks
make aha-mont64         # one benchmark (or: make one BENCH=aha-mont64)
make GSF=300            # scale the measured work (see below)
make clean              # remove build/
```

Every benchmark produces exactly three files:

```
build/<name>/<name>.elf   build/<name>/<name>.map   build/<name>/<name>.objdump
```

Objects and elibc are compiled into `build/obj/<name>/` and deleted once the ELF is linked, so
`build/` holds nothing else and every build starts from scratch.

| variable | default | meaning |
|---|---|---|
| `GSF`  | 1 | `GLOBAL_SCALE_FACTOR`: how many times `benchmark()` repeats inside the timed region (linear) |
| `HEAT` | 1 | `WARMUP_HEAT`: cache warm-up passes, run *before* the timed region |

**Toolchain.** A `riscv32-unknown-elf` GCC with soft-float (`ilp32`) libraries. The Makefile asks
the compiler for its `rv32im/ilp32` libgcc and newlib, so a multilib toolchain and one built for
`rv32im` alone both work; it stops with an error if `$(RISCV)` holds neither. Developed with
GCC 15.1.0; 14.2.0 and 16.1.0 also build.

## Run

Load `build/<name>/<name>.elf` with Aquila's UART boot loader. The benchmark prints on the UART:

```
Embench Score(Total Ticks): <N>
```

`<N>` is the time between `start_trigger()` and `stop_trigger()` (`boardsupport.c`), from
`clock()` in `elibc/time.c`: `mcycle` converted to 1 MHz ticks at `CPU_FREQ_HZ` (50 MHz in
`elibc/time.h`), i.e. microseconds. Change `CPU_FREQ_HZ` if the core runs at another clock.
Despite the label it is the raw time, not an Embench score: a score divides the reference
platform's time by it, multiplies by `GSF` and takes the geometric mean over all benchmarks
(`doc/README.md`, "Computing a benchmark value for speed").

## Reproducibility

An ELF is fully determined by the commit, the compiler version and the make variables: the same
three give a byte-identical ELF wherever the repository is checked out. Record the compiler with
any result (`readelf -p .comment <elf>`). Changing it moves code — GCC 14.2 shifts `start_trigger`
by 12 bytes in `md5sum` and `qrduino` against 15.1 — so anything keyed on code addresses must be
re-derived after a compiler change.

## Changes from upstream

Only `examples/riscv32/Aquila/` is added; `src/` and `support/` are untouched. This follows
Embench's porting rules (`doc/README.md`): board code in a configuration directory, and one set
of compiler and linker flags for every benchmark.

- `examples/riscv32/Aquila/`: Makefile build flow, `boardsupport.c` (UART output and cycle count),
  `link.ld`, and a copy of Aquila's elibc from [eisl-nctu](https://github.com/eisl-nctu) as the
  C library.
- Every benchmark is compiled `-std=gnu17`: the sources are pre-C23, and under C23 (GCC 15's
  default) `wikisort`'s `typedef uint8_t bool;` is a syntax error. The other 18 compile to the
  same code either way.
- Every benchmark links newlib's `libm` and `libc` after elibc (Embench's `user_libs`). Only two
  pull anything from them: `slre` the `_ctype_` table and `wikisort` `sqrt()`.

# Embench&#x2122;: Open Benchmarks for Embedded Platforms

This repository contains the Embench&#x2122; free and open source benchmark
suite.  These benchmarks are designed to test the performance of deeply
embedded systems.  As such they assume the presence of no OS, minimal C
library support and in particular no output stream.

The rationale behind this benchmark is described in "Embench™: An Evolving
Benchmark Suite for Embedded IoT Computers from an Academic-Industrial
Cooperative: Towards the Long Overdue and Deserved Demise of Dhrystone" by David
Patterson, Jeremy Bennett, Palmer Dabbelt, Cesare Garlati, G. S. Madhusudan
and Trevor Mudge (see https://tmt.knect365.com/risc-v-workshop-zurich/agenda/2#software_embench-tm-a-free-benchmark-suite-for-embedded-computing-from-an-academic-industry-cooperative-towards-the-long-overdue-and-deserved-demise-of-dhrystone).

The benchmarks are largely derived from the Bristol/Embecosm Embedded
Benchmark Suite (BEEBS, see https://beebs.mageec.org/), which in turn draws
its material from various earlier projects.  A full description and user
manual is in the [`doc` directory](./doc/README.md).

## Stable benchmark versions

The following git tags may be used to select the version of the repository for
a stable release.

- `embench-0.5`
- `embench-1.0`

The following is are development releases

- `embench-2.0rc1`
- `embench-2.0rc2`

## Using the benchmarks

The benchmarks can be used to yield a single consistent score for the
performance of a platform and its compiler tool chain.  The mechanism for this
is described in the [user manual](./doc/README.md).

- The benchmarks should all compile to fit in 64kB of program space and use no
  more than 64kB of RAM

- The measurement of execution performance is designed to use "hot" caches.
  Thus each benchmark executes its entire code several times, before starting
  a timing run.

- Execution runs are scaled to take approximately 4 second of CPU time.  This
  is large enough to be accurately measured, yet means all 19 benchmarks,
  including cache warm up can be run in a few minutes.  The scaling factor is
  configurable to make Embench suitable for machines of a wide range of
  performance.

- The benchmarks are designed to be run on either real or simulated
  hardware. However for meaningful execution performance results any simulated
  hardware must be strictly cycle accurate.

## Structure of the repository

The top level directory contains Python scripts to build and execute the
benchmarks. The following are the key top level directories.

- [`examples`](./examples): containing examples for Embench build configurations
  for different boards.

- [`doc`](./doc): The user manual for Embench.

- [`src`](./src): The source for the benchmarks, one directory
  per benchmark.

- [`support`](./support): The generic wrapper code for
  benchmarks.

- [`pylib`](./pylib): Support code for the python scripts

## Licensing

Embench is licensed under the GNU General Public License version 3 (GPL3).
See the COPYING file for details.  Some individual benchmarks are also
available under different licenses.  See the comments in the individual source
files for details.

The code base is OpenChain compliant, with SPDX license identifiers provided
throughout.
