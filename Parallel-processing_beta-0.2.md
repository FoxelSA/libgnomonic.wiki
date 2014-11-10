## Overview

All the implemented algorithms of the library have a parallelized implementation using [OpenMP](http://openmp.org/wp/). In reality, the standard algorithm implementation are mono-threaded front-end to the parallelized algorithm in which the actual code is written. The parallelized algorithms have simply an extra integer parameter that specify the desired number of threads to use.

## Case study

As case study, we consider here the equirectangular mapping rotation transform with a _6000_ by _3000_ pixels _RGB_ image. The computer is a small form factor Intel(R) Core(TM) i7-4500U CPU @ 1.80GHz, with two physical cores and four threads, and _16_ GB of memory. The following figure shows the execution time according to the number of thread : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/para-tim.png?raw=true" width="512"> 
</p>

One can see that using four threads, taking advantage of hyper-threading technology, the execution time is reduced by more than twice according to mono-threaded measure.