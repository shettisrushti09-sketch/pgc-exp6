# Experiment 6: CUDA Memory Optimization

## 1. Overview

This experiment explores GPU memory optimization techniques using NVIDIA CUDA. It demonstrates how memory access patterns, shared memory utilization, and memory coalescing influence GPU performance.

The experiment implements and compares different CUDA approaches for matrix transpose and matrix multiplication using an NVIDIA GPU.

## 2. Objectives

- Understand GPU global memory access patterns.
- Compare coalesced and uncoalesced memory accesses.
- Implement matrix transpose using CUDA.
- Optimize memory access using shared memory.
- Understand and avoid shared memory bank conflicts.
- Implement and benchmark CUDA matrix multiplication.
- Analyze the impact of memory optimization on GPU performance.

## 3. Hardware and Software Requirements

### Hardware

| Component | Specification |
|---|---|
| GPU | NVIDIA GeForce RTX 5060 Ti |
| Compute Capability | 12.0 |

### Software

- NVIDIA CUDA Toolkit
- NVIDIA CUDA Compiler (`nvcc`)
- Microsoft Windows
- C/C++ development environment

## 4. Experiment Implementation

### Part A: Matrix Transpose

Matrix transpose is implemented using two different memory access approaches.

**1. Uncoalesced Memory Access**

- Uses a straightforward transpose approach.
- Results in inefficient global memory access patterns.
- Demonstrates the performance limitations of uncoalesced memory operations.

**2. Coalesced Memory Access**

- Uses optimized memory access patterns.
- Improves global memory transaction efficiency.
- Demonstrates the benefits of memory coalescing.

### Part B: Shared Memory Optimization

This section uses CUDA shared memory to optimize matrix transpose.

Key techniques:

- Loading matrix elements into shared memory.
- Synchronizing threads using `__syncthreads()`.
- Using tiled memory access.
- Applying padding to shared memory tiles to reduce bank conflicts.

### Part C: CUDA Matrix Multiplication

This section implements matrix multiplication using CUDA.

The implementation demonstrates:

- Parallel execution using CUDA threads and blocks.
- GPU computation using global memory.
- Performance measurement of matrix multiplication.
- Analysis of GPU execution time.

## 5. Compilation and Execution

Compile the CUDA program using:

```bash
nvcc -O2 -o exp6.exe exp6.cu
```

Run the executable:

```bash
exp6.exe
```

## 6. Experimental Results

The experiment evaluates the performance of different CUDA memory access techniques.

### Matrix Transpose

| Technique | Execution Time |
|---|---|
| Uncoalesced | Refer to execution output |
| Coalesced | Refer to execution output |

### Shared Memory Optimization

The shared memory implementation demonstrates how tiled memory access and padding can improve memory efficiency.

### Matrix Multiplication

Execution performance is evaluated using the CUDA implementation.

*Actual benchmark values will be documented from the experiment output.*

## 7. Screenshots

The `screenshots/` directory contains the experimental execution outputs and performance results.

Screenshots will be added here to document the implementation and experimental observations.

## 8. Observations

- Coalesced memory access improves global memory access efficiency.
- Uncoalesced memory access can introduce unnecessary memory transactions.
- Shared memory enables efficient data reuse between threads in a block.
- Shared memory padding helps reduce bank conflicts.
- CUDA performance depends on memory access patterns and GPU execution characteristics.

## 9. Conclusion

This experiment demonstrates the importance of memory optimization in GPU programming using NVIDIA CUDA.

Through matrix transpose and matrix multiplication, different memory access techniques were explored and compared. The experiment highlights how coalesced memory access, shared memory tiling, and bank conflict avoidance can contribute to improved GPU performance.

## 10. Repository Structure

```text
pgc-exp6/
│
├── exp6.cu
├── screenshots/
├── .gitignore
└── README.md
```

---

**Course:** Parallel & GPU Computing Lab  
**Experiment:** 6 – CUDA Memory Optimization  
**GPU:** NVIDIA GeForce RTX 5060 Ti
