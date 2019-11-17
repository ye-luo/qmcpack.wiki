To enable OpenMP offload to GPUs in QMCPACK, use the following cmake flag.
```
-DENABLE_OFFLOAD=1
```
# Nvidia GPU

In conjunction with CUDA math libraries, add the following cmake flag.
```
-DENABLE_CUDA=1 # This is not the QMC_CUDA flag for the CUDA kernels.
```

When using XL 16.1.1 which doesn't support C++14, use the following cmake line on Summit
```
cmake -DCMAKE_C_COMPILER=mpixlc -DCMAKE_CXX_COMPILER=mpixlC \
      -DENABLE_OFFLOAD=1 -DENABLE_CUDA=1 \
      -DCMAKE_CXX_FLAGS="-D__cplusplus=201402L -isystem /sw/summit/gcc/6.4.0/include/c++/6.4.0/powerpc64le-none-linux-gnu -qgcc_cpp_stdinc=/sw/summit/gcc/6.4.0/include/c++/6.4.0" \
      -DCMAKE_CXX_STANDARD_LIBRARIES=/sw/summit/gcc/6.4.0/lib64/libstdc++.a \
      ..
```

Known issues:
1. When OpenMP offload and CUDA are both enabled with the Clang compiler, there is some cuda execution failure.

# AMD GPU
Using AOMP compiler
```
cmake -D CMAKE_C_COMPILER=/usr/lib/aomp/bin/clang  -D CMAKE_CXX_COMPILER=/usr/lib/aomp/bin/clang++  -D CMAKE_C_FLAGS="-march=native"    -D CMAKE_CXX_FLAGS="-march=native -Xopenmp-target=amdgcn-amd-amdhsa -march=gfx906"       -D OFFLOAD_TARGET="amdgcn-amd-amdhsa"       -D CMAKE_FIND_ROOT_PATH=/opt/math-libraries/OpenBLAS/current       -D QMC_MPI=0 -D ENABLE_OFFLOAD=1 ..
```