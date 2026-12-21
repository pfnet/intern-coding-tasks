# LT44 Development ML/HPC Application on MN-Core

## Coding Task
For this theme, solve the following two tasks.
- Task 1: (Undisclosed problem)
- Task 2: Factory Anomaly Detection

Please provide your solution using one of the following languages:
- Python3
- C++

## Thematic Task
Please answer both Problem A and Problem B.

### Problem A

Please answer both Problem A-1 and Problem A-2 within two A4 pages total.

#### Problem A-1

The function `init_matrices()` implemented in `problem_a.py` returns a dense matrix and a sparse one with identical content.
Conduct a benchmark of the implementations of matrix-vector multiplication `A @ x` in SciPy for both formats and discuss the results.

Requisites:

- Include the benchmark program in your submission
- Choose a computation environment and fix it throughout your report
- Choose a matrix dimension `N` that is sufficient for a fruitful discussion and fix it throughout your report
- Vary the non-zero element density `p` and discuss its effect on performance
- Assume an application that repeatedly performs matrix-vector multiplication with a fixed matrix when designing the benchmark

Hints:

- It will be better to confirm that the absolute performance is reasonable in your report in addition to comparison of dense and sparse implementations
- Typically a range of `p` from 0 to about 0.2 is likely sufficient for a fruitful discussion
- Consider also Problem A-2 when choosing the computation environment

#### Problem A-2

Choose an application for which sparse matrix-vector multiplication (SpMV) can be a performance bottleneck, and estimate the application's performance using the same computation environment and the same SpMV implementation as in Problem A-1.
Then discuss performance optimizations specialized for this application and this computation environment.

### Problem B

Please answer the following within two A4 pages total.

Discuss the architectural characteristics required for an accelerator designed for LLM inference, as well as the software stack needed to support that architecture.
