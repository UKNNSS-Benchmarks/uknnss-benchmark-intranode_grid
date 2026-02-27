# UK-NNSS Intranode bandwidth benchmark

This benchmark tests the performance of the intranode communications fabric 
by measuring the bandwidth of the GPU to GPU transfer using a single node run
of the QCD Grid benchmark software.

## Status

Stable

## Maintainers

- @aturner-epcc ([https://github.com/aturner-epcc](https://github.com/aturner-epcc))

## Overview

### Software

- [https://github.com/aportelli/grid-benchmark](https://github.com/aportelli/grid-benchmark)

## Building the benchmark

**Important:** All results submitted should be based on the following repository commits:

- grid-benchmark repository: [c7457a8](https://github.com/aportelli/grid-benchmark/commit/c7457a85b6a0d9d1578838af11477cb41b1a5764)
- Grid repository: [6165931](https://github.com/paboyle/Grid/commit/6165931afaa53a9885b6183ff762fc2477f30b51)

Any modifications made to the source code and build/installation files must be 
shared as part of the bidder submission under the same licence as the BabelStream
software.

## Permitted modifications

Offerors are permitted to modify the benchmark in the following ways.

- Only modify the source code to resolve unavoidable compilation or runtime errors. The
  [Grid systems directory](https://github.com/paboyle/Grid/tree/develop/systems) has many examples
  of configuration and run options known to work on a variety of systems in case of e.g. linking
  errors or runtime issues.
- For compilation on systems with only ROCm 7.x and greater available, it is permitted to use
  the workaround described below as a substitute for code modification. Workarounds
  of this nature are permitted if unresolvable compilation errors otherwise occur.
- For NVIDIA GPUs, CUDA versions 11.x or 12.x are recommended. If only CUDA 13 or more recent
  is available, we provide a workaround below.
- For AMD GPUs, ROCm version 6.x is recommended since Grid is incompatible with ROCm
  version 7.x without minor code modifications. If only ROCm 7.x is available, we provide
  a workaround below.

### Manual build

See the build instructions in the [Grid benchmark repository](https://github.com/UKNNSS-Benchmarks/uknnss-benchmark-grid).

## Running the benchmark

### Required tests

The bidder is required to run the following tests with the following 

- Single node Grid runs across all compute nodes:
  + 1 MPI process per GPU/GCD
  + Appropriate Grid `--mpi` option for a single node. For example `--mpi 1.1.1.4` for 
    nodes with 4 GPU/GCD, `--mpi 1.1.2.4` for nodes with 8 GPU/GCD
- The difference between the maximum measured 48^4, direction 7 bandwidth and the minimum
  measured 48^4, direction 7 bandwidth must be equal to or less than 5% of the mean measured
  48^4, direction 7 bandwidth.

### Benchmark execution

Example run line from testing on the [IsambardAI](https://docs.isambard.ac.uk/specs/#system-specifications-isambard-ai-phase-2) system

```bash
srun \
        --cpu-bind=sockets ./gpu_launch.sh "${app}" \
        --json-out "${job_info_dir}/result.json" \
        --mpi 1.1.1.4 \
        --accelerator-threads 8 --comms-overlap --shm 8192 --shm-mpi 1\
        --threads 72 &> "${job_info_dir}/log"
```

## Reporting results

The primary figure of merit (FoM) is the mean, 48^4, direction 7 comms test
bandwidth (GB/s) from the JSON output file produced by the benchmark.

The bidder should provide:

- The minimum, maximum and mean FoM across all nodes/devices
  for the two test configurations
- Details of any modifications made to the `Grid` or `Benchmark_Grid` source code
  released under the same licence as the software itself
- The compilation process and configuration settings used for the benchmark results - 
  including makefiles, compiler versions, dependencies used and their versions or
  Spack environment configuration and lock files if Spack is used
- The job submission scripts and launch wrapper scripts used (if any)
- A list of options passed to the benchmark code
- All output files from running the benchmarks

## Example output

An example fragment from the JSON file containing the bandwidth metric of interest.
The FoM in this case is 973.732 GB/s.

```
    {
      "L": 48,
      "bytes": 127401984,
      "dir": 7,
      "partial_shared_mem": false,
      "rate_GBps": {
        "error": 0.14656497271660374,
        "max": 977.5682286302781,
        "mean": 973.7324648013746
      },
      "shared_mem": true,
      "time_usec": 974.825
    }
```

## License

This benchmark description and associated files are released under the MIT license.
