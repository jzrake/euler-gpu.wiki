# Practicing with shared memory
## 06/03/2021
## **1D**
Malcolm Roberts suggested we use cyclic (periodic) indices for the threads
to avoid numerous branch statements. Effectively, since each thread
ID can work on multiple cells, cyclically permuting them at the extents of
the thread blocks is sufficient.  
<br>
Today, we plan to implement this method to remove the need for many branch
statements that account for the boundaries of the thread blocks. Note that
using shared memory in 1D will not yield more efficient results, but it is
very efficient for multi-dimensional problems because of fewer accesses to the
global memory. 

On the LDS, using cyclic indexing gave a speed up of 4969 -> 5429 Mzps for an
array size of 2^16 elements. Note that to achieve ~4900 Mzps, we needed
to pull 
`
hipDeviceSyncrhonize();
`
from the fold iterations. 
<br>

`Array_size = 2e24 total zones`

`nBlocks    = 8 x 8 = 64 total blocks`

`Git SHA = 5ccebe`

|Code/Machine   | V100           | P100  | Mi50 | Mi100  |
| ------------- | -------------- |-------|------|--------| 
| 1D FPF        | 2870           | fill  | 1920 |        |
| 1D FPZ        | 4340           | fill  | 5330 |        |
| 1D LDS        | 4220           |       | 5670 |        |
| 2D FPF        | 1320           |       | 980  |        |
| 2D FPZ        | *3160 - 3880   |       | 1760 |        |
| 2D LDS        | *3300 - 4100   |       | 1830 |        |

* indicates a run where the performance increased from this initial benchmark values
* Note that the HIP language is very sensitive to the order of coalesced reads
in the thread arrays. 

Here are `rocprof` results for the 1D versus 2D LDS code version on an MI50:
```
Hardware: MI50
Codes: euler1d_hip_lds and euler2d_hip_lds
Array size: 2^24 in 1D and 4096^2 in 2D
Thread group: 64 in 1D and 8x8 in 2D

Metric                       1D         2D
Gzps                     5.6700     1.8300
GPUBusy                100.0000   100.0000
VALUBusy                78.4275    45.9963
SALUBusy                 2.0000     1.0000
L2CacheHit              57.4555    35.0000
MemUnitBusy             80.5982    44.9988
MemUnitStalled          63.3110    19.0293
WriteUnitStalled         0.0065     3.0329
```

## **2D**
The 2D version that uses the flux buffer goes from 260 -> 460 Mzps when
switching to computing the flux on the fly. We are seeing a huge slow down
when converting the 2D CUDA code to the HIP version. For example, when running
the CUDA example at 1024^2, we see output of roughly 1700 Mzps, and this 
increases with larger grids. On HIP we see values of roughly 500 Mzps and they 
get worse with increasing grid size. When computing the fluxes on the fly, we
saw the cuda speed double from 1700 -> 3400 Mzps for 8 x 8 blocks.  