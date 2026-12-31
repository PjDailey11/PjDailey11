# PJ Dailey

CS student at St. Edward's University in Austin (math minor), graduating December 2027.
I work on compilers, GPU performance and systems code. Looking for Summer 2027 internships.

## Current work
- **LLVM (X86 backend), PR in review:** [#217776](https://github.com/llvm/llvm-project/pull/217776) restores `tzcnt` + `shl` on BMI1 targets after an InstCombine fold turned the shift into a slower multiply.
- **Triton autotuner research** (advisor: Dr. Isabel Cachola): testing how reliably the autotuner picks the fastest GPU kernel.

## Projects
- [Matching engine](https://github.com/PjDailey11/Ultra-Low-Latency-Matching-Engine): C++23 order book with an io_uring server and SBE codec. Median add about 23 ns on a desktop 12th-gen Intel.
- [Vector search engine](https://github.com/PjDailey11/SIMD-AcceleratedDistributedVectorSearchEngine): HNSW index in C with AVX2 distance kernels and a sharded C++ gRPC service.

C++, C, CUDA, Python, x86 assembly · perf, Valgrind, GDB, CMake

[LinkedIn](https://linkedin.com/in/pjdailey) · pjdailey13@gmail.com
