Welcome to the RAJA-fork-lw-sched wiki!

This wiki is maintained by the repository's (currently) only developer, Vivek Kale. 

# Description

The repository contains a fork of RAJA in which a low-overhead scheduling library is used as a submodule so that the ```forall statement can use one of the loop scheduling strategies developed from the low-overhead loop scheduling library.

The mixed static/dynamic loop scheduling strategy is the core loop scheduling strategy of the library. All other loop strategies in the library are optimizations over the core loop scheduling strategy. The library facilitates for other loop scheduling strategies not derived from the core loop scheduling strategy.

For a loop of an application program implemented using the RAJA library, when an application programmer specifies the policy omp_lws, the most optimized loop scheduling strategy of the low-overhead loop scheduling library is used within the RAJA library to schedule iterations of the loop to CPU cores of a node of a supercomputer.