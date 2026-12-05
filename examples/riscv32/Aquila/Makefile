# ======================================================================
#  Embench-IoT for Aquila SoC
# ======================================================================

EMBENCH_DIR = $(shell pwd -P)/../../..
LIBC        = elibc

RISCV_ABI = -march=rv32ima_zicsr_zifencei -mabi=ilp32

# Overridable from the command line, e.g. `make GSF=300`, so the measured region can be
# enlarged without editing this file. Defaults are embench's own, so a plain `make` is
# unchanged. GSF multiplies the work inside benchmark() -- benchmark_body nests
# `for lsf` around `for gsf`, so it is linear. HEAT is warm_caches()'s argument and runs
# *before* start_trigger, i.e. outside the measured window.
GSF  ?= 1
HEAT ?= 1
CROSS   = riscv32-unknown-elf
CCPATH  = $(RISCV)/bin

CC      = $(CCPATH)/$(CROSS)-gcc
LD      = $(CCPATH)/$(CROSS)-ld
AR      = $(CCPATH)/$(CROSS)-ar
OD      = $(CCPATH)/$(CROSS)-objdump
SIZE    = $(CCPATH)/$(CROSS)-size

# Which libgcc/newlib variant to link. Ask the compiler, but ask about plain rv32im/ilp32
# rather than $(RISCV_ABI): gcc's multilib matching is exact, so rv32ima_zicsr_zifencei
# matches no entry and falls back to the toolchain's default multilib -- which on an
# rv32imad toolchain is built for *hardware* double and so has no __adddf3/__muldf3/__ltdf2
# at all, while this target has no FPU and needs them. rv32im/ilp32 is the right subset:
# soft-float, and every instruction in it is in rv32ima too.
#
# This resolves to .../rv32im/ilp32/ on a multilib toolchain and to the base directory on a
# toolchain configured for rv32im alone, so it is correct in both layouts. Verified to
# produce byte-identical ELFs to the hand-written .../$(GCCVER)/rv32im/ilp32 path it
# replaced, on gcc 15.1.0.
LIB_ABI = -march=rv32im -mabi=ilp32
GCC_LIB = $(shell $(CC) $(LIB_ABI) -print-libgcc-file-name)
NEWLIB  = $(dir $(shell $(CC) $(LIB_ABI) -print-file-name=libc.a))

# Catch a toolchain that cannot serve this target before the link fails with a page of
# undefined soft-float symbols. Developed against gcc 15.1.0; 14.2.0 and 16.1.0 also work.
ifeq ($(wildcard $(GCC_LIB)),)
$(error no libgcc for $(LIB_ABI) under RISCV=$(RISCV) -- is $(CC) a riscv32 cross compiler?)
endif

CFLAGS  = -Wall -O3 $(RISCV_ABI) \
          -fno-builtin -mstrict-align \
          -fdata-sections -ffunction-sections \
          -I$(LIBC) -I$(EMBENCH_DIR)/support \
          -I$(EMBENCH_DIR)/examples/riscv32/Aquila \
	  -DGLOBAL_SCALE_FACTOR=$(GSF) -DWARMUP_HEAT=$(HEAT) \
	  -DHAVE_BOARDSUPPORT_H -std=gnu17

LDFLAGS = -gc-sections -Tlink.ld

BENCHMARKS = aha-mont64 crc32 depthconv edn huffbench matmult-int md5sum \
	     nettle-aes nettle-sha256 sglib-combined statemate tarfind ud \
	     nsichneu picojpeg qrduino xgboost slre wikisort

# Embench's rules (doc/README.md, "Recording reliable results") ask for the same compiler
# and linker flags for every benchmark, so CFLAGS above and USER_LIBS here apply to all 19.
# Both were verified to leave every ELF byte-identical to the per-benchmark settings they
# replaced (on gcc 15.1.0, GSF 1 and 300).
#
# -std=gnu17: the sources are pre-C23. libwikisort.c:36 does `typedef uint8_t bool;` guarded
# by `#ifndef true`; under C23 -- gcc 15's default, where gcc 14 defaulted to C17 -- `bool`
# is a keyword while `true` is still not a macro, so the guard passes and the typedef is a
# syntax error. The other 18 compile to the same code either way.
#
# USER_LIBS (Embench's `user_libs`): two benchmarks need one symbol elibc does not provide,
# taken from the matching rv32im/ilp32 newlib. -lelibc comes first, so the linker searches
# these only for symbols still unresolved and pulls just the objects that define them; the
# other 17 pull nothing from them.
#   slre     isdigit/isspace/isxdigit/tolower are macros indexing newlib's _ctype_ table
#            (libc_a-ctype_.o, pure data)
#   wikisort one sqrt() at libwikisort.c:386, for WikiSort's block sizing (libm)
USER_LIBS = -L$(NEWLIB) -lm -lc


# ── Targets ──
.PHONY: all one clean $(BENCHMARKS)

all: $(BENCHMARKS)

one: $(BENCH)

# Every benchmark is built from scratch in build/obj/<name>/ -- its objects and its own
# libelibc.a -- which is deleted once the ELF is linked. build/ then holds only
# build/<name>/<name>.elf, .map and .objdump, and no object outlives a change of GSF, HEAT
# or compiler.
$(BENCHMARKS):
	@echo ""
	@echo "======== Building $@ ========"
	@rm -rf build/obj/$@
	@mkdir -p build/obj/$@/elibc build/$@
	@for src in $(EMBENCH_DIR)/src/$@/*.c; do \
	    $(CC) $(CFLAGS) -I$(EMBENCH_DIR)/src/$@ -c $$src \
	        -o build/obj/$@/$$(basename $$src .c).o || exit 1; \
	done
	$(CC) $(CFLAGS) -c $(EMBENCH_DIR)/support/main.c   -o build/obj/$@/embench_main.o
	$(CC) $(CFLAGS) -c $(EMBENCH_DIR)/support/beebsc.c -o build/obj/$@/beebsc.o
	$(CC) $(CFLAGS) -c boardsupport.c                  -o build/obj/$@/boardsupport.o
	$(CC) $(CFLAGS) -c $(LIBC)/crt0.c   -o build/obj/$@/elibc/crt0.o
	$(CC) $(CFLAGS) -c $(LIBC)/stdio.c  -o build/obj/$@/elibc/stdio.o
	$(CC) $(CFLAGS) -c $(LIBC)/stdlib.c -o build/obj/$@/elibc/stdlib.o
	$(CC) $(CFLAGS) -c $(LIBC)/string.c -o build/obj/$@/elibc/string.o
	$(CC) $(CFLAGS) -c $(LIBC)/time.c   -o build/obj/$@/elibc/time.o
	$(CC) $(CFLAGS) -c $(LIBC)/uart.c   -o build/obj/$@/elibc/uart.o
	$(AR) rcs build/obj/$@/libelibc.a build/obj/$@/elibc/*.o
	$(LD) $(LDFLAGS) -Map=build/$@/$@.map \
	    build/obj/$@/*.o \
	    -Lbuild/obj/$@ -lelibc $(USER_LIBS) $(GCC_LIB) \
	    -o build/$@/$@.elf
	$(OD) -d build/$@/$@.elf > build/$@/$@.objdump
	$(SIZE) build/$@/$@.elf
	@rm -rf build/obj/$@
	-@rmdir build/obj 2>/dev/null || true

clean:
	rm -rf build
