## Practicing with shared memory
# 06/03/2021
Malcolm Roberts suggested we use cyclic (periodic) indices for the threads
to avoid numerous branch statements. Effectively, since since each thread
ID can work on multiple blocks, cyclically permuting them at the extents of
the thread blocks is sufficient.  
<br>
Today, we are working on 