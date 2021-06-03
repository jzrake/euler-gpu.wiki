# Hydro codes on the GPU
This wiki is for notes from the Penguin Computing GPU Hackathon, June 1-4 2021.

## Running on Hudson/Greene (GPU + Singularity)
SSH into the Greene/Hudson HPC cluster, launch an interactive session on a GPU node, and start a singularity container:
``` bash
ssh <NYU-netid>@gw.hpc.nyu.edu 
ssh <NYU-netid>@greene.hpc.nyu.edu
srun --gres=gpu:<GPU-NAME>:1 --pty /bin/bash
singularity exec /scratch/work/public/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
```

**IF RUNNING HIP CODE ON NVIDIA GPU** <br>
You must first bind the cuda toolkit from the host
```bash
singularity exec --nv --bind /share/apps/cuda/11.1.74:/usr/local/cuda  /scratch/work/public/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
``` 
Export the hip runtime to Nvidia platform
```bash
export HIP_PLATFORM=nvidia; export HIP_COMPILER=nvcc; export HIP_RUNTIME=cuda
```
Bind the cuda path to the system library path
```bash
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
```

Now you are ready to run your GPU code. 

## Running on POD
```bash
ssh <POD-username>@<POD-login-node>
srun --gres=gpu:1 --pty /bin/bash
module load singularity
singularity exec /public/apps/singularity/containers/AMD/rocm420/namd3.rocm420.ubuntu18.sif /bin/bash
```
## See the available GPUs on the system
```
lshw -C display
rocminfo # for AMD platforms
```

## Notes from team sessions:

### Tuesday, June 1
```
hipcc-nvcc
HIP_PLATFORM=nvidia hipcc <your code>
-Xcompiler -fPIC
-Xcompiler=-fPIC
```
[Efficient matrix transpose in CUDA][1]


[1]: https://developer.nvidia.com/blog/efficient-matrix-transpose-cuda-cc

Circular indexing can be a useful strategy

rocprof can be a useful profiling. See:

https://docs.google.com/document/d/1zRhy-0IaHJ1X3ghakc7lxmf2UUy8bc6xWImr2Vx-6PE/edit
