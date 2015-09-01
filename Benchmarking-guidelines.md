# Instructions for benchmark report

Tenders should supply a benchmark report for every system
configuration proposed. Two sets of instructions are provided, one for
Intel Xeon Phi “Knights Landing” systems and one for NVIDIA “Pascal”
GPUs. Since these devices are not available at the time of writing of
this tender, the examples provided were obtained on currently
available generations of accelerators. As information of the new
accelerators becomes available, the instructions may be adapted. The
instructions will therefore be maintained on this website. Interested
tenderers can subscribe to the [RSS feed of this
wiki](https://github.com/g-koutsou/cy-tera/wiki.atom) such that they
are notified of any changes to these instructions. Alternatively they
may contact the Contracting Authority directly and ask to be notified of any changes.

It is assumed these instructions will be followed in a command line
interface, within BASH or a similar shell.  We begin with instructions
for the GPUs. The instructions for the Xeon Phi follow, with
references to the GPU instructions when this is necessary.

## NVIDIA Pascal GPUs

For NVIDIA GPUs, this tender requires benchmarks using the QUDA open
source community code. The source code can be obtained via github:

[https://github.com/lattice/quda](https://github.com/lattice/quda)

These instructions were checked using quda version 7.1, but should be
applicable to upcoming versions of quda. The Contracting Authority
will carry out this evaluation with upcoming versions and may update
these instructions when necessary.

### Obtaining and compiling QUDA
Once quda has been cloned from github:

```shell
git clone https://github.com/lattice/quda.git
```

the build should be configured:

```shell
./configure CC=cc --with-cuda=$CUDA_DIR --enable-pthreads --enable-device-pack --enable-multi-gpu --enable-twisted-clover-dirac --disable-milc-interface --with-mpi=$MPI_DIR CXX=CC
```

Some explanation of the options provided are given:
* `CC`: defines the C compiler. This should be the MPI compiler wrapper (e.g. `mpicc`) for this specific case since we are compiling for multi-gpu support
* `CXX`: defines the C++ compiler. The same comments about the MPI wrapper as above apply.
* `--with-cuda=`: should point to the directory where CUDA is installed. For example, if this directory is set to the environment variable `$CUDA_DIR`, then `nvcc` should be under `$CUDA_DIR/bin/nvcc`
* `--with-mpi=`: should point to the directory where MPI is installed. For example, if this directory is set to the environment variable `$MPI_DIR`, then `mpicc` should be under `$MPI_DIR/bin/mpicc`

After successful completion of the configure script, typing:
```shell
make
```	
should build the library and the test programs.
### Reporting QUDA benchmarks
Two sets of benchmarks are required:
* Single GPU benchmarks: this is to determine the maximum problem size and the performance obtained on a single GPU
* Multi-GPU benchmarks: this is to determine the performance and scaling of the code on multiple GPUs
Note that QUDA assumes one GPU per MPI process. This must be taken into account when running multi-node benchmarks.
1. Single GPU

First of all, the QUDA resource path should be set:
```shell
export QUDA_RESOURCE_PATH=./
```

This will tell QUDA to create a database with the optimal parameters (number of CUDA threads and blocks) within the current directory.

For a single GPU, first run the `./quda/tests/invert_test` program, e.g.:
```shell
mpiexec –n 1 ./quda/tests/invert_test --sdim <L> --tdim <T> --prec double --prec_sloppy half --dslash_type clover
```

One should run this twice for each set of parameters. In the first run
QUDA sweeps over a number of possible thread and block choices and
stores the optimal. In this first run the performance obtained is
unreliable because it is contaminated by the tuning time. In the
second run QUDA will use the tuned parameters (provided
`QUDA_RESOURCE_PATH` was set during the first run) giving more
representative performance results.  One should use powers of 2, or 3
times a power of two for `L`, and `T = 2xL`. One should then increase
`L` until the maximum problem size allowable by memory is
achieved. For instance, on an NVIDIA Kepler K20X card which has 6GB of
Graphics Memory, the maximum `L`, `T` allowed is `L=32`, `T=64`. An
example of the output of the entire run is given in the file named
[`cg-ngpu1-double-half-L32T64.log`](../tree/master/log-files/quda/single/cg-ngpu1-double-half-L32T64.log). The
number to quote is the GFlop/sec of the entire linear solver which in
the file provided is given on the line:

```
Done: 24 iter / 1.14104 secs = 229.881 Gflops, total time = 5.77 secs 
```

In addition, three runs are required for the single GPU case. These should be carried out using: `./quda/tests/dslash_test`, e.g:

```shell
mpiexec –n 1 ./quda/tests/dslash_test --sdim <L> --tdim <T> --prec <PREC> --dslash_type clover
```

using the values of `L`, `T` obtained above and for three values of
`<PREC>`, namely: `half`, `single`, and `double`. Examples are
provided in the files
[`dslash-ngpu1-half-L32T64.log`](../tree/master/log-files/quda/single/dslash-ngpu1-half-L32T64.log),
[`dslash-ngpu1-single-L32T64.log`](../tree/master/log-files/quda/single/dslash-ngpu1-single-L32T64.log) and
[`dslash-ngpu1-double-L32T64.log`](../tree/master/log-files/quda/single/dslash-ngpu1-double-L32T64.log). The number to quote is the line
beginning with `GFLOPS = `. The tenderers should provide these four
files and the following summary table:

**Problem size:** `L = 32, T = 64`

|    Test program    |     Precision     | Performance [Gflop/s] |                 Log file                   |
|:------------------:|:-----------------:|:---------------------:|:------------------------------------------:|
|  `invert_test` | `half/double` |                 229.9 | [`cg-ngpu1-double-half-L32T64.log`](../tree/master/log-files/quda/single/cg-ngpu1-double-half-L32T64.log) |
|  `dslash_test` |   `half`      |                 456.1 | [`dslash-ngpu1-half-L32T64.log`](../tree/master/log-files/quda/single/dslash-ngpu1-half-L32T64.log)    |
|  `dslash_test` |  `single`     |                 231.2 | [`dslash-ngpu1-single-L32T64.log`](../tree/master/log-files/quda/single/dslash-ngpu1-single-L32T64.log)  |
|  `dslash_test` |  `double`     |                 114.9 | [`dslash-ngpu1-double-L32T64.log`](../tree/master/log-files/quda/single/dslash-ngpu1-double-L32T64.log)  |

The tenderers are expected to provide the four files listed under the Log file column.

2. Multiple GPUs

For multiple GPUs, the tenderers are asked to run the invert_test program:
```shell
mpiexec –n <N> ./quda/tests/invert_test --xdim <lx> --ydim <ly> --zdim <lz> --tdim <lt> --prec double --prec_sloppy half --dslash_type clover –-tgridsize <nt> --zgridsize <nz> --ygridsize <ny> --xgridsize <nx>
```

`<N>` is the total number of MPI processes, or GPUs, and `<nt>`, `<nz>`, `<ny>` and `<nx>` are the number of processes over which the `t, z, y` and `x` directions of the lattice will be subdivided. Therefore, one must choose these numbers such that `N=nx*ny*nz*nt`. Also, the “global problem dimensions” are `Lx = nx*lx`, `Ly = ny*ly`, `Lz = nz*lz`, `T = nt*lt`.

Tenderers should carry out a weak scaling test. This means keeping the local problem size constant while increasing the number of GPUs. The local problem size is given by: `lx*ly*lz*lt`. The tenderers can choose the local volume and vary the number of GPUs, with the restriction that one of the configurations should result in a global volume size of `Lx=Ly=Lz=64` and `T=128`. It is preferable that this configuration be not the one with all GPUs but an intermediate one. The largest configuration should include all GPUs of the machine.

The results should be summarized in a table such as the following:

|  `N` | `(nx, ny, nz, nt)` | `Lx`, `Ly`, `Lz`, `T`  | Performance [GFlop/s] | Speed-up | Efficiency |           Log file                              |
|-----:|-------------------:|:----------------------:|----------------------:|---------:|-----------:|:-----------------------------------------------:|
|  `2` | `1,1,1,2`          | `32,32,32,64`          |                 449.3 |     1.00 |       1.00 | [`cg-ngpu2-double-half-L32x32x32xT64.log`](../tree/master/log-files/quda/parallel/cg-ngpu2-double-half-L32x32x32xT64.log)   |
|  `4` | `1,1,1,4`          | `32,32,32,128`         |                 897.7 |     1.98 |       0.99 | [`cg-ngpu4-double-half-L32x32x32xT128.log`](../tree/master/log-files/quda/parallel/cg-ngpu4-double-half-L32x32x32xT128.log)  |
|  `8` | `1,1,2,4`          | `32,32,64,128`         |                1753.1 |     3.90 |       0.97 | [`cg-ngpu8-double-half-L32x32x64xT128.log`](../tree/master/log-files/quda/parallel/cg-ngpu8-double-half-L32x32x64xT128.log)  |
| `16` | `1,2,2,4`          | `32,64,64,128`         |                3410.2 |     7.59 |       0.95 | [`cg-ngpu16-double-half-L32x64x64xT128.log`](../tree/master/log-files/quda/parallel/cg-ngpu16-double-half-L32x64x64xT128.log) |
| `32` | `2,2,2,4`          | `64,64,64,128`         |                5757.8 |    12.81 |       0.80 | [`cg-ngpu32-double-half-L64x64x64xT128.log`](../tree/master/log-files/quda/parallel/cg-ngpu32-double-half-L64x64x64xT128.log) |

In this table, speed-up is with respect to the first row `(N=2)`. The Efficiency is given by:

```txt
Speed-up / (N / N0)
```

where `N0` is the reference number of GPUs, i.e. the number of GPUs in the first column, in this case `N0=2`. An efficiency of 1 is considered perfect scaling, while an efficiency of lower than 0.5 is considered not acceptable. This column will be used as a metric to evaluate the scalability of the machine, in addition to the absolute performance sustained. As can be easily confirmed the local problem size for the above is fixed to `(32,32,32,32)`. The above results were obtained on a CrayXC30 system, with 1 NVIDIA Kepler K20X GPU per node. 
Note that every time the parallelization changes QUDA may repeat the tuning, meaning a second run will be required for reliable performance results.

## Intel Xeon Phi “Knights Landing” (KNL)
For KNL, this tender requires benchmarks using the QPhiX open source community code, which implements the same kernels as QUDA but for Xeon Phi architectures. The source code can be obtained via github:

[https://github.com/JeffersonLab/qphix](https://github.com/JeffersonLab/qphix)

These instructions were checked using qphix commit `a69b54a97c45ffa224bc4650106c8c76b6ff2bde`, but should be applicable to upcoming versions of qphix. The Contracting Authority will carry out this evaluation with upcoming versions and may update these instructions when necessary.

### Obtaining and compiling QPHIX

Qphix can be cloned from github:

```shell
git clone https://github.com/JeffersonLab/qphix.git
```

Before building qphix, the QMP library should be built as it is a dependency. QMP is also cloned from github:

```shell
git clone https://github.com/usqcd-software/qmp
```

QMP should be built for the MIC architecture. This might be important if cross compiling. E.g. for compiling with a current Xeon Phi system as a target on a CPU host, one would specify:

```shell
./configure --prefix=$QMP_DIR CC=mpiicc CFLAGS="-mmic -std=c99" --with-qmp-comms-type=MPI --host=x86_64-linux-gnu --build=none-none-none
```

After configuring and then typing `make`, and `make install`, QMP should be installed under `$QMP_DIR`, i.e. `libqmp.a` should appear under `$QMP_DIR/lib`. 

Once QMP is installed, qphix will need to be configured. From under the qphix top directory, one can configure with:

```shell
./configure --enable-parallel-arch=parscalar --enable-proc=MIC --enable-soalen=8 --enable-clover --enable-openmp --enable-cean --enable-mm-malloc CXXFLAGS="-openmp -mmic -vec-report -restrict -mGLOB_default_function_attrs=\"use_gather_scatter_hint=off\" -g -O2 -finline-functions -fno-alias -std=c++0x" CFLAGS="-mmic -vec-report -restrict -mGLOB_default_function_attrs=\"use_gather_scatter_hint=off\" -openmp -g  -O2 -fno-alias -std=c9l9" CXX=mpiicpc CC=mpiicc --host=x86_64-linux-gnu --build=none-none-none --with-qmp=$QMP_DIR
```

Most of these options are taken from the `README` file included with the package for Xeon Phi 7120, and therefore tenderers should refer to this file for changes in case of KNL. The `mpiicc` and `mpiicpc` are MPI wrappers provided by Intel which wrap the Intel compilers `icc` and `icpc` respectively. After successful completion of the QPhiX configure script, typing:

```shell
make
```
	
should build the library and the test programs.

### Reporting QPhiX benchmarks

Two sets of benchmarks are required:
* Single KNL benchmarks: this is to determine the performance obtained on a single Xeon Phi
* Multi-KNL benchmarks: this is to determine the performance and scaling of the code on multiple Xeon Phis

1. Single KNL
Since KNL Xeon Phis are placed on a socket with direct access to host memory, this step differs from that in the case of GPUs. Here we ask the tenderers to demonstrate the largest problem size which fits into so-called “near memory”. This means the largest problem size for which main memory of the node (so-called “far memory”) is not required or utilised. As an indication, for currently available Xeon Phis with 16 GBytes of memory, the largest problem size one can run is in the vicinity of `L=48`, `T=64`.
The test program to run is `time_clov_noqdp` under `./qphix/tests/`:

```shell
./time_clov_noqdp -x 64 -y 64 -z 64 -t 64 -by 4 -bz 4 -pxy 1 -pxyz 0 -c 60 -sy 1 -sz 4 -minct 1 -compress12 -geom 1 1 1 1 -i 5 -prec d
```

The above is an example for a 7110P Xeon Phi card, for the case `L=64`, `T=64`. While increasing the problem size, a sharp drop in performance should be observed when the data will require main memory. Alternatively, there may be mechanisms for specifying or monitoring the use of each memory level. In either case the tenderers should indicate how the result was obtained.

Options that may require adjustment on KNL are: `-by`, `-bz`, `-pxy`, `–pxyz`, `-sy`, `-sz`. Recommendations for these are expected to be provided by the QPhiX package developers for KNL once the technology is available. Furthermore, the `–c` option specifies the number of cores and therefore should also be adjusted for KNL.

For preparing these guidelines, qphix was run in so-called native mode, which should be the closest approximation to a KNL system. `time_clov_noqdp` should be run as specified above for three values of the `–prec` option: `h`, `s`, and `d`, which correspond to half, single and double precision. The results of the run should be provided in three files. A table summarizing the results follows, for the case of `L=32`, `T=64` on 7110P:

| Precision | Op eo [Gflop/s] | Op full [Gflop/s] | CG [Gflop/s] | BiCGstab [Gflop/s] |  Log file                         |
|:---------:|----------------:|------------------:|-------------:|-------------------:|:---------------------------------:|
| `half`      | 386.4           | 387.7             | 267.9        | 209.3              | [`qphix-half-L32T64.log`](../tree/master/log-files/qphix/single/qphix-half-L32T64.log)      |
| `single`    | 256.6           | 248.6             | 178.9        | 145.5              | [`qphix-single-L32T64.log`](../tree/master/log-files/qphix/single/qphix-half-L32T64.log)    |
| `double`    | 120.6           | 117.7             |  89.3        |  85.9              | [`qphix-double-L32T64.log`](../tree/master/log-files/qphix/single/qphix-half-L32T64.log)    |


The “Dslash eo” column is taken from the even/odd part of the benchmark. This is taken as the best performance under sections beginning with `Timing on cb=$c isign=$s` with `$c` either `0` or `1` and `$s` either `1` or `-1`. 

The “Dslash full” column is taken from the full operator part and is the best performance under sections beginning with `Timing M: isign=$s`.

CG and BiCGstab columns are taken as the best performance indicated in the lines beginning with `CG GFLOPS=` and `BICGSTAB GFLOPS=` respectively. The three files listed under “Log file” should be attached to the tender.
2. Multiple KNLs
For multiple KNLs, the same procedure should be followed as for GPUs, i.e. increasing the number of KNLs while keeping the local problem size fixed. As for the case of the GPUs, we therefore require a weak scaling during which one of the configurations results in a global problem size of `L=64`, `T=128`. An example of how to run this benchmark is:

```shell 
mpiexec.hydra -n <N> ./time_clov_noqdp -x <Lx> -y <Ly> -z <Lz> -t <T> -by 4 -bz 4 -pxy 1 -pxyz 0 -c 60 -sy 1 -sz 4 -minct 1 -compress12 -geom <nx> <ny> <nz> <nt> -i 5 -prec <prec>
```

Although this will likely not be relevant for a Xeon Phi system with the KNLs as primary processors and not co-processors, for this specific example here we note that we had to specify `I_MPI_MIC=enable` to tell MPI to execute the binaries on the Xeon Phi cards.
 
As in the case of GPUs, `<N>` is the total number of MPI processes, or KNLs, and `<nt>, <nz>, <ny>` and `<nx>` are the number of processes over which the `t`, `z`, `y` and `x` directions of the lattice will be subdivided. Therefore, one must choose these numbers such that `N=nx*ny*nz*nt`. Also, `Lx` should be divisible by `nx`, `Ly` by `ny`, `Lz` by `nz` and `T` by `nt`. The local problem size is therefore: `lx`, `ly`, `lz`, `lt` with `lx=Lx/nx, ly=Ly/ny, lz=Lz/nz` and `lt=T/nt`

The results should be summarized in a table such as the following:


|`N` | `(nx, ny, nz, nt)` | `Lx, Ly, Lz, T` | Precision | CG Performance [GFlop/s] | Speed-up | Efficiency | Log file |
|---:|:---:|:---:|:---:|---:|---:|---:|:---:|
| `1` | `1,1,1,1` | `48,48,48,24` |  Half | 279 | 1.00 | 1.00  | [`qphix-nphi1-h-L48x48x48xT24.log`](../tree/master/log-files/qphix/parallel/qphix-nphi1-h-L48x48x48xT24.log)
|   |         |             |Single | 176 | 1.00 | 1.00  | [`qphix-nphi1-s-L48x48x48xT24.log`](../tree/master/log-files/qphix/parallel/qphix-nphi1-s-L48x48x48xT24.log)
|   |         |             |Double | 86 | 1.00 | 1.00   | [`qphix-nphi1-d-L48x48x48xT24.log`](../tree/master/log-files/qphix/parallel/qphix-nphi1-d-L48x48x48xT24.log)
| `2` | `1,1,1,2` | `48,48,48,48` | Half | 435 | 1.56 | 0.78   | [`qphix-nphi2-h-L48x48x48xT48.log`](../tree/master/log-files/qphix/parallel/qphix-nphi2-h-L48x48x48xT48.log)
|   |         |             | Single | 254 | 1.44 | 0.72 | [`qphix-nphi2-s-L48x48x48xT48.log`](../tree/master/log-files/qphix/parallel/qphix-nphi2-s-L48x48x48xT48.log)
|   |         |             | Double | 133 | 1.55 | 0.77 | [`qphix-nphi2-d-L48x48x48xT48.log`](../tree/master/log-files/qphix/parallel/qphix-nphi2-d-L48x48x48xT48.log)
| `3` | `1,1,1,3` | `48,48,48,72` | Half  | 597  | 2.13 | 0.71 | [`qphix-nphi3-h-L48x48x48xT72.log`](../tree/master/log-files/qphix/parallel/qphix-nphi3-h-L48x48x48xT72.log)
|   |         |             | Single | 380 | 2.16 | 0.72 | [`qphix-nphi3-s-L48x48x48xT72.log`](../tree/master/log-files/qphix/parallel/qphix-nphi3-s-L48x48x48xT72.log)
|   |         |             | Double | 198 | 2.30 | 0.77 | [`qphix-nphi3-d-L48x48x48xT72.log`](../tree/master/log-files/qphix/parallel/qphix-nphi3-d-L48x48x48xT72.log)
| `4` | `1,1,1,4` | `48,48,48,96` | Half | 742 | 2.66 | 0.66   | [`qphix-nphi4-h-L48x48x48xT96.log`](../tree/master/log-files/qphix/parallel/qphix-nphi4-h-L48x48x48xT96.log)
|   |         |            | Single | 501 | 2.85 | 0.71  | [`qphix-nphi4-s-L48x48x48xT96.log`](../tree/master/log-files/qphix/parallel/qphix-nphi4-s-L48x48x48xT96.log)
|   |         |            | Double | 262 | 3.05 | 0.76  | [`qphix-nphi4-d-L48x48x48xT96.log`](../tree/master/log-files/qphix/parallel/qphix-nphi4-d-L48x48x48xT96.log)

As can be easily confirmed the local problem size for the above is fixed to `(48,48,48,24)`. The above results were obtained on a cluster system of four nodes, using one 7110P Xeon Phi per node. The twelve log files must be attached to the tender.