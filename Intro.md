# Welcome to the Zaratan wiki!

The starting point for the Zaratan docs is here [https://hpcc.umd.edu/](https://hpcc.umd.edu/). The upper red panel has lots of links with useful stuff. This will be better organized later, but for now, here are some useful bits and pieces of knowledge.


## Storage space and where to run stuff


## Submitting jobs

Zaratan uses the [Slurm scheduler](https://slurm.schedmd.com/) for jobs (which is different from the NCAR HPC, which uses PBS). Some examples of scripts can be found [here](https://hpcc.umd.edu/hpcc/help/examples.html).

For example, to request a single A100 GPU for 15 minutes you can use

```bash
#!/bin/tcsh
#SBATCH -t 15:00
#SBATCH -N 1
#SBATCH -p gpu
#SBATCH --gres=gpu

cd /lustre/payerle
./run_my_gpu_code
```

You can learn more about request specific resources [here](https://hpcc.umd.edu/hpcc/help/jobs.html#features) and about GPUs [here](https://hpcc.umd.edu/hpcc/help/jobs.html#gpu).


## Modules

Searching for available modules can be done with `module avail`. For example `module avail julia` produces

```bash
login-1:scratch$ module avail julia
---------------------------------------------------------------------------- /software/modulefiles/modules/rhel8 -----------------------------------------------------------------------------
julia/1.6.3/gcc/(default)        julia/1.6.3/gcc/9.4.0/zen2(default)  julia/gcc/9.4.0/(default)       julia/gcc/9.4.0/zen2/1.6.3  
julia/1.6.3/gcc/9.4.0/(default)  julia/gcc/(default)                  julia/gcc/9.4.0/zen2/(default)  
```

Loading modules can be done with `module load` (and this usually recommended to use `module purge` beforehand to get rid of potentially undesired modules that were previously loaded). So to load Julia and CUDA one can issue:

```bash
login-1:scratch$ module purge
login-1:scratch$ module load julia cuda
Loading julia/gcc/9.4.0/zen2/1.6.3
  Loading requirement: gcc/9.4.0
login-1:scratch$ module list
Currently Loaded Modulefiles:
 1) gcc/9.4.0(default)   2) julia/gcc/9.4.0/zen2/1.6.3   3) cuda/gcc/9.4.0/zen2/11.6.2  
```