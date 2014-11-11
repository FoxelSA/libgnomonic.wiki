## Overview

All the implemented algorithms of the library have a parallelized implementation using [OpenMP](http://openmp.org/wp/). In facts, the standard algorithms implementation are mono-threaded front-ends to the parallelized algorithm in which the actual code is written. The parallelized algorithms have simply an extra integer parameter that specify the desired number of threads to use.

## Case study

As case study, we consider here a _18_ megapixel equirectangular mapping on which a rotation is applied. The rotation algorithm is executed with an order six (bipentic) interpolation method as parameter. The case study is performed on a small form factor computer with _Intel i7-4500U_ at _1.80GHz_ with two physical cores and four threads. The considered computer offers _16GB_ of memory. The following figure shows the results of execution times according to the number of asked threads : 

<p align="center">
<img src="https://github.com/FoxelSA/libgnomonic/blob/master/doc/image/release-v0_2/para-tim.png?raw=true" width="512"> 
</p>

One can see that using four threads, taking advantage of hyper-threading technology, the execution time is reduced by more than twice according to mono-threaded measure.