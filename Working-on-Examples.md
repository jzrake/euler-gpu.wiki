## Practicing with shared memory
# 06/03/2021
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
array size of $2^16$ elements. When pulling 
c```
hipDeviceSyncrhonize();
```
from the fold iterations gave a modest speed up from roughly 4700 -> 4900 Mzps. 