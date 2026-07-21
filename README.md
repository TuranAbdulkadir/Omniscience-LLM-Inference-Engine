# Omniscience LLM Inference Engine

> Bare-metal Large Language Model inference engine using AVX-512 SIMD intrinsics for hardware-accelerated matrix multiplication.

![C](https://img.shields.io/badge/Language-C11-blue)
![SIMD](https://img.shields.io/badge/SIMD-AVX--512-green)

## Features

- Real AVX-512 GEMM (General Matrix Multiplication) kernel
- Zero external ML library dependencies (no PyTorch/TensorFlow)
- FMA (Fused Multiply-Add) instructions for maximum throughput
- Cache-line aligned memory access patterns

## Build

```bash
gcc -mavx512f -O3 -o omniscience src/simd/gemm_kernel.c
```

## License

MIT License (c) 2025 Abdulkadir Turan
