Procedures for using GPU compete clusters POD, NYU Hudson, etc.

We will coalesce needed information to run on various GPUs

## Logging on Hudson/Greene (GPU + Singularity)
### SSH into HPC cluster

```
ssh <NYU-netid>@gw.hpc.nyu.edu # or
ssh <NYU-netid>@greene.hpc.nyu.edu
```
### Launch interactive session on GPU
```
srun --gres=gpu:<GPU-NAME>:1 --pty /bin/bash
```
### Launch Singularity container
```
singularity exec /scratch/work/public/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
```

Now you are ready to run your GPU code. 

## Running on POD (GPU + Singularity)
```bash
ssh <POD-username>@<POD-login-node>
srun --gres=gpu:1 --pty /bin/bash
module load singularity
singularity exec /public/apps/singularity/containers/AMD/rocm420/namd3.rocm420.ubuntu18.sif /bin/bash
```
## See the available GPUs on the system
```
lshw -C display
```

## Session with Malcolm Roberts
```
hipcc-nvcc

HIP_PLATFORM=nvidia hipcc <your code>

-Xcompiler -fPIC
-Xcompiler=-fPIC

https://developer.nvidia.com/blog/efficient-matrix-transpose-cuda-cc/
```

To get device info on AMD machines:

```
rocminfo
```
 



# Version with possible edit conflicts below --

Procedures for using GPU computing clusters: POD, NYU Hudson, etc.

## Logging on Hudson/Greene (GPU + Singularity)
### SSH into HPC cluster
`
ssh <NYU-netid>@gw.hpc.nyu.edu
`
<br>
`
ssh <NYU-netid>@greene.hpc.nyu.edu
`
### Launch interactive session on GPU
`
srun --gres=gpu:<GPU-NAME>:1 --pty /bin/bash
`
### Launch Singularity container
`
singularity exec /scratch/work/public/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
`
<br>
Now you are ready to run your GPU code. 

## Running on POD (GPU + Singularity)
```bash
ssh <POD-username>@<POD-login-node>
srun --gres=gpu:1 --pty /bin/bash
module load singularity
singularity exec /public/apps/singularity/containers/AMD/rocm420/namd3.rocm420.ubuntu18.sif /bin/bash
```
## See the available GPUs on the system
`
lshw -C display

## 6/1/21 Session with Malcolm Roberts and Joe Schoonover

hipcc-nvcc

HIP_PLATFORM=nvidia hipcc <your code>

-Xcompiler -fPIC

-Xcompiler=-fPIC

https://developer.nvidia.com/blog/efficient-matrix-transpose-cuda-cc/`

rocminfo

