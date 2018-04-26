# Instructions for benchmark report

These are instructions on how to prepare the QCD benchmark report for
CyI/HPCF/CyTera/2017.

The main benchmark program is the same for all architectures,
providing interfaces to two solver libraries:

* [`DDalphaAMG`][mg] for CPUs

* [`QUDA`][quda] for GPUs

## Dependencies and order of build:
1. Build the [c-lime][lime], [Mini-XML][mxml], and [HDF5][hdf5]
   libraries, which are dependencies. The first two are fairly
   straight forward. The latter needs to be compiled with parallel
   (MPI) support.

1. Build [`QuaHoG`][qhg]. You should only need to adapt one of the
   `Makefile.in.*` files and copy it to `Makefile.in` so that it can
   be included by the main make file. A generic example is provided in
   `Makefile.in.EXAMPLE` and other examples specific to other systems
   are provided. [`QuaHoG`][qhg] depends on [`c-lime`][lime],
   [`HDF5`][hdf5] and [`Mini-XML`][mxml].

1. Build the solver libraries:
	* For CPUs build [`DDalphaAMG`][mg]. Instructions
      are in the `README`. [`DDalphaAMG`][mg] requires
	  [`c-lime`][lime]. It also uses SSE intrinsics, which can be
	  turned off by omitting the `-DSSE` flag.

	* For GPUs, checkout branch [`develop`][develop] of
      [`QUDA`][quda]. The benchmark has been tested with `sm_60` on
      Pascal GPUs with QUDA [`develop`][develop] branch commit
      [`fdd8e97081ecc90dbd895974cd349a941d43c640`][commit] and
      CUDA 9.1.85. Use the
      [instructions for compiling with CMake](https://github.com/lattice/quda/wiki/Building-QUDA-with-cmake). Important
      CMake configuration parameters to include are:
		- `CMAKE_BUILD_TYPE`, set to `RELEASE`
		- `QUDA_GPU_ARCH`, set to `sm_60` for Pascal GPUs or `sm_70` for Volta. 
		- `QUDA_DIRAC_TWISTED_CLOVER`, set to `ON`
		- `QUDA_MPI`, set to `ON`

1. Build [`hadstruct-progs`][main].
	* For CPUs, checkout the [`bench`][hs-bench] branch.

	* For GPUs, checkout the [`quda`][hs-quda] branch.

	Adjust the `Makefile` to point to the locations of the
    dependencies that have been built in the previous
    steps. Successful compilation will result in the binary `main`.

## Running the benchmarks

The program to run is `main`, the result of the last step. The single
input data-set is the gauge-field configuration (which we will refer
to as the "config"), which we make available on Dropbox:

[`https://www.dropbox.com/sh/qtnfzecxchbwc1t/AADDYCuMNAJr3LfpcpATGfsja`](https://www.dropbox.com/sh/qtnfzecxchbwc1t/AADDYCuMNAJr3LfpcpATGfsja)

We include two configs. One with a problem size of `L`=64 and `T`=128,
i.e. 64 grid-points in the x, y and z dimensions and 128 grid-points
in time, and one with `L`=64 and `T`=192. The former has file name
`conf_64c128.0350` and the latter has file name `conf_64c192.0020`. The
`main` program takes as command line argument an xml file which
includes run-time parameters. Use the one provided in
`tests/run-64c128.ini.xml` or `tests/run-64c192.ini.xml` depending on
the problem size that will be used. The entries in these files that
should be modified are:

* The full path of the configuration file downloaded from Dropbox,
  which should be entered between the `</config>` tags.

* The full path of the directory where the output data will be written, which should be
  entered between the `</corrs-dir>` and `</props-dir>` tags.

* The number of processes, which should be entered between the
  `</procs>` tags. These are four numbers, with order `pt`, `px`, `py`
  and `pz`, and they should divide the respective dimension of the
  global problem size, i.e. `L%px==0`, `L%py==0`, `L%pz==0`, and
  `T%pt==0` must all be satisfied. The total number of MPI ranks must
  be `px*py*pz*pt`. When using QUDA and GPUs, only one MPI rank per
  GPU can be used.

## Reporting requirements

One benchmark __must__ be run using __all GPUs of the system__ and one
benchmark __must__ be run using __all CPUs of the system__. Additional
runs __must__ be carried out for evaluating the system scalability,
and are detailed in the tender document. In addition:

1. Tenderers __must__ make available the output of the run, i.e. a
   file containing the output to `stdout`. We include an example from
   a run on GPUs using QUDA for both the [`64c192`][gpu-64c192-log]
   and [`64c128`][gpu-64c128-log] problem sizes. We include an example
   from a run on CPUs using DDalphaAMG for the
   [`64c128`][cpu-64c128-log] problem size. From this output we will
   determine the computational performance of the system based on the
   Gflops reported, as well as the I/O to storage achieved based on
   the write speed reported at the end.  

    __Note for GPU runs__: when running the GPU code, make sure to set
   the environment variable `QUDA_RESOURCE_PATH` and run the benchmark
   __at least twice__ without changing `px`,`py`,`pz`,`pt`. During the
   first run of any combination of parameters, QUDA will try
   multiple set-ups (e.g. CUDA threads per block) to find the optimal,
   potentially affecting the timing and therefore performance
   reported. After the first run ends successfully, the result of the
   optimization will be saved to a file in
   `QUDA_RESOURCE_PATH`. Subsequent runs will use this file giving
   faster time-to-solution.

1. Tenderers __must__ make available the two files created in the `</corrs-dir>` directory as specified in the input file `run-*.ini.xml`. The two files will have file names:  

    - `mesons_sx51sy63sz46st003_gN90a0p2_aN50a0p5.h5`  
    - `nucleons_sx51sy63sz46st003_gN90a0p2_aN50a0p5.h5`  

	for the `64c128` problem size (both CPU and GPU versions will
    produce the same files) and

	- `mesons_sx51sy63sz46st189_gN90a0p2_aN50a0p5.h5`  
	- `nucleons_sx51sy63sz46st189_gN90a0p2_aN50a0p5.h5`

	for the `64c192` problem size. These files will be used to
    determine the correctness of the run. Up to the solver tolerance,
    they should reproduce the numbers in the files to which we link to
    here:

    - [`mesons_sx51sy63sz46st003_gN90a0p2_aN50a0p5.h5`][mesons_64c128]
    - [`nucleons_sx51sy63sz46st003_gN90a0p2_aN50a0p5.h5`][nucleons_64c128]

    - [`mesons_sx51sy63sz46st189_gN90a0p2_aN50a0p5.h5`][mesons_64c192]
    - [`nucleons_sx51sy63sz46st189_gN90a0p2_aN50a0p5.h5`][nucleons_64c192]

	Note the size of these files, namely 11 GB, 65 GB, 16 GB, and 97 GB respectively.  

[mg]: http://github.com/sbacchio/DDalphaAMG
[qhg]: http://github.com/g-koutsou/QuaHoG
[quda]: https://github.com/lattice/quda
[main]: http://github.com/g-koutsou/hadstruct-progs
[lime]: http://github.com/usqcd-software/c-lime
[mxml]: https://github.com/sharpee/mxml
[HDF5]: https://www.hdfgroup.org/
[develop]: https://github.com/lattice/quda/tree/develop
[commit]: https://github.com/lattice/quda/commit/fdd8e97081ecc90dbd895974cd349a941d43c640
[hs-bench]: https://github.com/g-koutsou/hadstruct-progs/tree/bench
[hs-quda]: https://github.com/g-koutsou/hadstruct-progs/tree/quda
[nucleons_64c128]: https://www.dropbox.com/s/jqaehwbejzw5xa6/nucleons_sx51sy63sz46st003_gN90a0p2_aN50a0p5.h5
[mesons_64c128]: https://www.dropbox.com/s/fpoyy2zb7gnrq4y/mesons_sx51sy63sz46st003_gN90a0p2_aN50a0p5.h5
[nucleons_64c192]: https://www.dropbox.com/s/zyn8w6s2z3mr1r8/nucleons_sx51sy63sz46st189_gN90a0p2_aN50a0p5.h5
[mesons_64c192]: https://www.dropbox.com/s/1dfgivzakpubgyh/mesons_sx51sy63sz46st189_gN90a0p2_aN50a0p5.h5
[gpu-64c128-log]: ./gpu-64c128-log.txt
[cpu-64c128-log]: ./cpu-64c128-log.txt
[gpu-64c192-log]: ./gpu-64c192-log.txt
