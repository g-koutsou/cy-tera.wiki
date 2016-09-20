#### NVIDIA Pascal GPUs

For NVIDIA GPUs, this tender requires benchmarks using the QUDA open
source community code. The source code can be obtained via github:

[https://github.com/lattice/quda](https://github.com/lattice/quda)

These instructions were checked using quda version 0.8

### Obtaining and compiling QUDA
Clone Quda from github:

```git
git clone https://github.com/lattice/quda.git
```

there is a CMake build system for configuring the compile-time
variables. Important features which should be enabled are:

* `MPI_CXX_COMPILER` and `MPI_C_COMPILER` which should point to the MPI compiler wrappers
* `QUDA_DIRAC_TWISTED_CLOVER` which should be `ON`
* `QUDA_GPU_ARCH` which should be set to `sm_50` for Pascal architecture GPUs
* `QUDA_GPU_COMMS` which should be set to `ON`
* `QUDA_MPI` which should be set to `ON`

### Reporting QUDA benchmarks

We expect multi-GPU benchmarks to determine the performance and
scaling of the code on multiple GPUs. Note that QUDA expects on GPU
per MPI process. This must be taken into account when running
multi-node benchmarks.

When run, QUDA carries out parameter sweeps to determine the optimal
number of threads per block and number of blocks for a given problem
size. The QUDA resource path should be set:

```sh
export QUDA_RESOURCE_PATH=./
```

such that QUDA stores the optimal parameters in a database for future
use. One should run QUDA twice for each new problem size, since
performance reported during a parameter sweep may be contaminated. For
the benchmarks, run the `invert_test` program:

```sh
mpiexec –n <N> ./quda/tests/invert_test --xdim <lx> --ydim <ly> --zdim <lz> --tdim <lt> --prec double --prec-sloppy half --dslash-type twisted-clover --tgridsize <nt> --zgridsize <nz> --ygridsize <ny> --xgridsize <nx>
```

`<N>` is the total number of MPI processes, or GPUs, and `<nt>`,
`<nz>`, `<ny>` and `<nx>` are the number of processes over which the
`t, z, y` and `x` directions of the lattice will be
subdivided. Therefore, one must choose these numbers such that
`N=nx*ny*nz*nt`. Also, the “global problem dimensions” are `Lx =
nx*lx`, `Ly = ny*ly`, `Lz = nz*lz`, `T = nt*lt`.

The number to quote is the GFlop/sec of the entire linear solver which
in the output is given on the line similar to the following:

```plain
Done: 24 iter / 1.14104 secs = 229.881 Gflops, total time = 5.77 secs 
```

Carry out a __strong__ scaling test, meaning keeping the global
problem size constant while increasing the number of GPUs. The global
problem size is given by: `Lx*Ly*Lz*Lt`. Submit results for two cases:

* `Lx=Ly=Lz=48` and `T=96`
* `Lx=Ly=Lz=64` and `T=128`.

A run using __all__ GPUs of the machine __must__ be submitted.

The results should be summarized in a table such as the following
(this example for `Lx=Ly=Lz=48`, `T=96`):

|  `N` | `(nt, nz, ny, nx)` | Performance [Gflop/s] | Speed-up | Efficiency |
|:----:|:------------------:|:---------------------:|:--------:|:----------:|
|  `12`|         `4,3,1,1`  |                  2149 |     1.00 |       1.00 |
|  `16`|         `4,4,1,1`  |                  2675 |     1.24 |       0.93 |
|  `18`|         `6,3,1,1`  |                  2960 |     1.38 |       0.92 |
|  `24`|         `8,3,1,1`  |                  3654 |     1.70 |       0.85 |
|  `32`|         `8,2,2,1`  |                  3946 |     1.84 |       0.69 |
|  `36`|         `4,3,3,1`  |                  3122 |     1.45 |       0.48 |
|  `48`|         `8,3,2,1`  |                  5747 |     2.67 |       0.67 |
|  `64`|         `8,4,2,1`  |                  7027 |     3.27 |       0.61 |
|  `72`|         `8,3,3,1`  |                  7481 |     3.48 |       0.58 |

In this table, speed-up is with respect to the first row `(N=12)`. The
Efficiency is given by:

```plain
Speed-up / (N / N0)
```

where `N0` is the reference number of GPUs, i.e. the number of GPUs in
the first column, in this case `N0=12`. The above results were
obtained on a Cray XC30 system, with 1 NVIDIA Kepler K20X GPU per
node. Note that every time the parallelization changes QUDA may repeat
the tuning, meaning a second run will be required for reliable
performance results.
