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
array size of $2^16$ elements. Note that to achieve $~4900$ Mzps, we needed
to pull 
`
hipDeviceSyncrhonize();
`
from the fold iterations. 
<br>
[Cuda = V100, HIP = Mi50]
<br>
Performance Table (FPZ) -- All speeds given in one million zones per second
|Language/DIM   | 2$^16$   | 2$^20$  | $2^24$ |
| ------------- | ------|-------|------|
| CUDA          | 3000  | fill  | 4300 |
| HIP           | 4969  | fill  | fill |

<br>

`Array_size = 2e24 total zones`

`nBlocks    = 8 x 8 = 64 total blocks`

`Git SHA = 7ea253e18`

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
<br>
Performance Table (LDS)
|Language/DIM   | 2$^16$   | 2$^20$  | 2$^24$ |
| ------------- | ------|-------|------|
| CUDA          | fill  | fill  | fill |
| HIP           | 5429  | fill  | fill |

## **2D**
The 2D version that uses the flux buffer goes from 260 -> 460 Mzps when
switching to computing the flux on the fly. We are seeing a huge slow down
when converting the 2D CUDA code to the HIP version. For example, when running
the CUDA example at $1024^2$, we see output of roughly 1700 Mzps, and this 
increases with larger grids. On HIP we see values of roughly 500 Mzps and they 
get worse with increasing grid size. When computing the fluxes on the fly, we
saw the cuda speed double from 1700 -> 3400 Mzps for 8 x 8 blocks.  
<br>
Performance Table (Cuda device = V100, HIP device = Mi50)
<br>
(FPS)
|Language/DIM   | 512 $^2$    | 1024 $^2$ | 2048 $^2$ |
| ------------- | --------|-------|------|
| CUDA          | [fill]  | 3800  | 3600 |
| HIP           | 800     | 1700  | 1700 |
<br>

(LDS)

|Language/DIM   | 512 $^2$ | 1024 $^2$ | 2048 $^2$ | 4096$^2$   |          |
| ------------- | -------- |-----------|-----------|------------|----------|
| CUDA          | [fill]   | 3800      | 3600      | fill       | fill     |
| HIP           | 800      | 1700      | 1700      | fill       | fill     | 


