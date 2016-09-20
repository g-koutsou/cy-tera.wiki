## Benchmarks
### CPUs and Xeon Phi

#### Main packages involved

This benchmark involves two main libraries and a third package which
calls functions to these libraries. The two main libraries are:

* [`DDalphaAMG`][mg] is the library which implements the
  computationally demanding iterative solvers.

* [`QuaHoG`][qhg] (or [`libqhg`][qhg]) is a library which prepares
  inputs and manipulates outputs to the DDalphaAMG solvers, while also
  handling the I/O.

An additional package, [`hadstruct-progs`][main] includes the main
program which calls [`libqhg`][qhg] and [`libDDalphaAMG`][mg]
routines.

#### Dependencies and order of build:
1. Build the [c-lime][lime], [Mini-XML][mxml], and [HDF5][hdf5]
   libraries, which are dependencies to the above packages. The first
   two are fairly straight forward. The latter needs to be compiled
   with parallel (MPI) support.

2. Build [`DDalphaAMG`][mg]. Instructions are in the
   `README`. [`DDalphaAMG`][mg] requires [`c-lime`][lime]. It also
   uses SSE intrinsics, which can be turned off by omitting the
   `-DSSE` flag.

3. Build [`QuaHoG`][qhg]. You should only need to adapt one of the
   `Makefile.in.*` files. One example is
   `Makefile.in.EXAMPLE`. [`QuaHoG`][qhg] depends on [`c-lime`][lime],
   [`HDF5`][hdf5] and [`Mini-XML`][mxml].


4. Build [`hadstruct-progs`][main]. Here you should checkout the
   `bench` branch first and `cd ./src/`. There is a `Makefile` to
   modify, with similar format to [`QuaHoG`][qhg]. All packages above
   are dependencies. The result is two binaries:
   - `bench-mg-64c128` for a hard-coded problem size of 64x64x64x128, and
   - `bench-mg-48c96` for a hard-coded problem size of 48x48x48x96.

#### Running the benchmarks

The the two `bench-mg-*` binaries should be run and their outputs
should be submitted with the tender. All parameters are
hard-coded. There are only a few parameters you should need to modify,
which require recompiling:

* The input data-set filenames (configurations) are hard-coded on line
  94 in both files. The configurations can be downloaded from Dropbox
  at:
  [`https://www.dropbox.com/sh/qtnfzecxchbwc1t/AADDYCuMNAJr3LfpcpATGfsja`](https://www.dropbox.com/sh/qtnfzecxchbwc1t/AADDYCuMNAJr3LfpcpATGfsja)

* The directory from which the configuration will be read and the
  outputs will be written is hard-coded in the string variable
  `data_dir` on line 46. This should also be changed accordingly.

* The number of processes is hard-coded on line 48. The product of the
  four elements of the integer array `procs` is the total number of
  processes. One cannot use an arbitrary number of processes. Namely, for
  the 64$^3$x128 problem, it is necessary that `procs[0] % 128 == 0`
  and `procs[1] % 64 == 0` and `procs[2] % 64 == 0` and `procs[3] % 64
  == 0`. For the $48^3$x96 problem it is necessary that `procs[0] %
  96 == 0` and `procs[1] % 48 == 0` and `procs[2] % 48 == 0` and
  `procs[3] % 48 == 0`

The benchmark should be run on as many different number of processes
as possible, but __must__ be run on the __whole system__ for both
problem sizes. An example output of the 48c96 problem size, using 1024
cores on SuperMUC is appended at the end of this document (with
elipses "..." denoting output omitted from this document for
brevity). The important lines are those similar to:

```Plain
+----------------------------------------------------------+
|       FGMRES iterations: 14     coarse average: 1175.57   |
| exact relative residual: ||r||/||b|| = 4.845097e-07      |
| elapsed wall clock time: 13.9943  seconds                |
|        coarse grid time: 11.9533  seconds (85.4%)        |
|  consumed core minutes*: 2.39e+02 (solve only)           |
|    max used mem/MPIproc: 5.28e-01 GB                     |
+----------------------------------------------------------+
*: only correct if #MPIprocs*#threads == #CPUs

 Coarse grid performance:      2777.39 Gflop/s
```

where the ` Coarse grid performance:` is the main metric of
performance. Additionally, the lines:

```Plain
Wrote /gpfs/work/pr74yo/di56sof3//mesons_sx02sy03sz04st01_gN50a4p0_aN50a0p5.h5 in 3.88537 sec, 0.814353 GB/sec
Wrote /gpfs/work/pr74yo/di56sof3//nucleons_sx02sy03sz04st01_gN50a4p0_aN50a0p5.h5 in 3.77504 sec, 5.36418 GB/sec
Wrote /gpfs/work/pr74yo/di56sof3//thrp_sx02sy03sz04st01_gN50a4p0_aN50a0p5_P0_dt11.up.h5 in 7.52592 sec, 1.72373 GB/sec
Wrote /gpfs/work/pr74yo/di56sof3//thrp_sx02sy03sz04st01_gN50a4p0_aN50a0p5_P0_dt11.dn.h5 in 7.22578 sec, 1.79533 GB/sec
Wrote /gpfs/work/pr74yo/di56sof3//thrp_sx02sy03sz04st01_gN50a4p0_aN50a0p5_P3_dt13.up.h5 in 7.65743 sec, 1.69413 GB/sec
Wrote /gpfs/work/pr74yo/di56sof3//thrp_sx02sy03sz04st01_gN50a4p0_aN50a0p5_P3_dt13.dn.h5 in 6.87869 sec, 1.88592 GB/sec
```

indicate parallel I/O efficiency, as these functions utilize parallel
HDF5 over MPI-I/O functions. Scalability and performance will be
evaluated based on the outputs supplied for these lines. Please follow
the same guidelines as those for reporting the GPU benchmarks
regarding the submission of speed-up and efficiency results of the CPU
or Xeon Phi benchmark and the storage I/O benchmark. An example using
512, 1024, 2048 and 4096 Haswell CPU cores on SuperMUC is shown below:

|    `N` | `(nt, nz, ny, nx)` | Performance [Gflop/s] | Speed-up | Efficiency | Bandwidth to storage [GB/s]|
|:------:|:------------------:|:---------------------:|:--------:|:----------:|:--------------------------:|
|   `512`|         `8,4,4,4`  |                1758.5 |     1.00 |       1.00 | 2.3                        |
|  `1024`|         `8,8,4,4`  |                2877.9 |     1.64 |       0.82 | 2.2                        |
|  `2048`|         `8,8,8,4`  |                5172.1 |     2.94 |       0.73 | 1.0                        |
|  `4096`|         `8,8,8,8`  |                7186.0 |     4.09 |       0.51 | 0.7                        |

An example output using 1024 cores of SuperMUC (Haswell partition) is attached [here](https://github.com/g-koutsou/cy-tera/tree/master/log-files).


[mg]: http://github.com/sbacchio/DDalphaAMG
[qhg]: http://github.com/g-koutsou/QuaHoG
[main]: http://github.com/g-koutsou/hadstruct-progs
[lime]: http://github.com/usqcd-software/c-lime
[mxml]: https://github.com/sharpee/mxml
[HDF5]: https://www.hdfgroup.org/