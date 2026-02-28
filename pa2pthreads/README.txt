Last name of Student 1:Khan
First name of Student 1:Zayan
Email of Student 1:
Last name of Student 2:
First name of Student 2:
Email of Student 2:

See the description of this assignment  for detailed reporting requirements 


Part B

Q2.a List parallel code that uses at most two barrier calls inside the while loop

  for (k = 0; k < no_iterations; k++) {
    for (i = my_start; i < my_end; i++)
      mv_compute(i);

    pthread_barrier_wait(&mybarrier);   /* barrier 1: all y ready */

    local_stop = 1;
    for (i = my_start; i < my_end && local_stop; i++)
      if (fabs(vector_x[i] - vector_y[i]) > ERROR_THRESHOLD) local_stop = 0;
    thread_stop[my_rank] = local_stop;

    for (i = my_start; i < my_end; i++)
      vector_x[i] = vector_y[i];

    pthread_barrier_wait(&mybarrier);   /* barrier 2: all x updated */

    local_stop = 1;
    for (i = 0; i < thread_count && local_stop; i++)
      if (!thread_stop[i]) local_stop = 0;
    if (local_stop) break;
  }


Q2.b Report parallel time, speedup, and efficiency for  the upper triangular test matrix case when n=4096 and t=1024.
Use 2 threads and 4  threads (1 thread per core) under blocking mapping, and block cyclic mapping with block size 1 and block size 16.
Write a short explanation on why one mapping method is significantly faster than or similar to another.

Sequential (1 thread) times (CSIL):
  Block mapping:     0.0732 s
  Block cyclic r=1:  0.0744 s
  Block cyclic r=16: 0.0742 s

2 threads:
  Mapping        | Time (s) | Speedup | Efficiency
  Block          | 0.0570   | 1.29    | 0.64
  Block cyclic r=1 | 0.0444 | 1.67    | 0.84
  Block cyclic r=16| 0.0418 | 1.78    | 0.89

4 threads:
  Mapping        | Time (s) | Speedup | Efficiency
  Block          | 0.0353   | 2.07    | 0.52
  Block cyclic r=1 | 0.0279 | 2.66    | 0.67
  Block cyclic r=16| 0.0335 | 2.21    | 0.55

Explanation: For an upper triangular matrix, row i requires (n-i) multiplications.
Block mapping assigns the top rows (heaviest work) to thread 0 and bottom rows
(lightest work) to the last thread, causing severe load imbalance. Threads finish
early and idle at the barrier. Block cyclic interleaves heavy and light rows across
threads, distributing work more evenly and achieving significantly better speedup
and efficiency.








Please indicate if your evaluation is done on CSIL and if yes, list the uptime index of that CSIL machine.

Yes, evaluation was done on CSIL.


-----------------------------------------------------------------
Part C

1. Report what code changes you made for blasmm.c.

Added the cblas_dgemv call inside the j-loop (lines 92-97). For each column j
of matrix B, the j-th column of C is computed as a matrix-vector product:

    const double *B_col = &B[j * K];
    double *C_col = &C_dgemv[j * M];
    cblas_dgemv(CblasColMajor, CblasNoTrans,
                M, K,
                1.0, A, LDA,
                B_col, INCX,
                0.0, C_col, INCY);

B_col points to the j-th column of B (column-major: offset j*K).
C_col points to the j-th column of C (column-major: offset j*M).
This computes C[:,j] = A * B[:,j] for each j, yielding C = A*B.


2. Conduct a latency and GFLOPS comparison of the above 3 when matrix dimension N varies as 50, 200, 800, and 1600.
Run the code in one thread and 8 threads on an AMD CPU server of Expanse.
List the latency and GFLOPs of  each method in each setting.
Explain why when N varies from small to large,  Method 1 with GEMM starts to outperform others.

Actual Expanse runs could not be performed (MKL not available on CSIL and No expanse account)
Numbers below are not available; the explanation is provided.

1 Thread (MKL_NUM_THREADS=1, OMP_NUM_THREADS=1):
  N    | Method       | Latency (s) | GFLOPS
  50   | DGEMM        | N/A         | N/A
  50   | DGEMV loop   | N/A         | N/A
  50   | Naive        | N/A         | N/A
  200  | DGEMM        | N/A         | N/A
  200  | DGEMV loop   | N/A         | N/A
  200  | Naive        | N/A         | N/A
  800  | DGEMM        | N/A         | N/A
  800  | DGEMV loop   | N/A         | N/A
  800  | Naive        | N/A         | N/A
  1600 | DGEMM        | N/A         | N/A
  1600 | DGEMV loop   | N/A         | N/A
  1600 | Naive        | N/A         | N/A


DGEMM's advantage grows with N because larger matrices make cache
reuse more valuable, SIMD gains are amortized over more work, and the
DGEMV-loop's repeated re-reading of A becomes increasingly expensive relative to
DGEMM's tiled approach that reuses A blocks across multiple columns of B.
