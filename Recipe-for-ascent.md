## Using clang
```
module load cmake essl netlib-lapack hdf5
module load llvm # this needs to be separated from the previous module load
module load gcc # I need to switch back to gcc for the netlib-lapack module

BASE=/ccsopen/home/gbercea/patch-compiler

export LD_LIBRARY_PATH=${BASE}/obj-release/lib:$LD_LIBRARY_PATH
export LIBRARY_PATH=${BASE}/obj-release/lib:$LIBRARY_PATH

export FFTW_HOME=/ccsopen/home/xw111luoye/opt/local
export BOOST_ROOT=/ccsopen/home/xw111luoye/opt/boost_1_67_0

export OMPI_CC=${BASE}/obj-release/bin/clang
export OMPI_CXX=${BASE}/obj-release/bin/clang++

git clone https://github.com/QMCPACK/qmcpack.git
cd qmcpack
mkdir build_clang
cd build_clang
cmake -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx \
      -DCMAKE_C_FLAGS=--gcc-toolchain=/sw/ascent/gcc/8.1.1 -DCMAKE_CXX_FLAGS=--gcc-toolchain=/sw/ascent/gcc/8.1.1 \
      -DENABLE_OFFLOAD=1 \
      ..

make -j32
```
Add CUDA part
```
cmake -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx \
      -DCMAKE_C_FLAGS=--gcc-toolchain=/sw/ascent/gcc/8.1.1 -DCMAKE_CXX_FLAGS=--gcc-toolchain=/sw/ascent/gcc/8.1.1 \
      -DENABLE_OFFLOAD=1 \
      -DENABLE_CUDA=1 -DCUDA_ARCH=sm_70 -DCUDA_HOST_COMPILER=/sw/ascent/gcc/6.4.0/bin/gcc \
      ..
```
In ./src/QMCWaveFunctions/CMakeFiles/qmcwfs.dir/Fermion/qmcwfs_generated_delayed_update_helper.cu.o.RELEASE.cmake
In CMAKE_HOST_FLAGS, remove `-fopenmp-targets=nvptx64-nvidia-cuda` and `--gcc-toolchain=/sw/ascent/gcc/8.1.1`

Use lomp
```
cmake -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx \
      -DCMAKE_C_FLAGS="--gcc-toolchain=/sw/ascent/gcc/8.1.1 -I${BASE}/lomp/lomp/source" \
      -DCMAKE_CXX_FLAGS="--gcc-toolchain=/sw/ascent/gcc/8.1.1 -I${BASE}/lomp/lomp/source" \
      -DCMAKE_EXE_LINKER_FLAGS=-L${BASE}/lomp/lomp/source/lib64 \
      -DENABLE_OFFLOAD=1 \
      -DENABLE_CUDA=1 -DCUDA_ARCH=sm_70 -DCUDA_HOST_COMPILER=/sw/ascent/gcc/6.4.0/bin/gcc \
      ..
```

## Using XL
```
module load cmake essl netlib-lapack hdf5
module load xl

export FFTW_HOME=/ccsopen/home/xw111luoye/opt/local
export BOOST_ROOT=/ccsopen/home/xw111luoye/opt/boost_1_67_0

mkdir build_xl
cd build_xl
cmake -DCMAKE_C_COMPILER=mpixlc -DCMAKE_CXX_COMPILER=mpixlC \
      -DENABLE_OFFLOAD=1 \
      -DCMAKE_CXX_FLAGS="-D__cplusplus=201402L -isystem /sw/ascent/gcc/6.4.0/include/c++/6.4.0/powerpc64le-none-linux-gnu -qgcc_cpp_stdinc=/sw/ascent/gcc/6.4.0/include/c++/6.4.0" -DCMAKE_CXX_STANDARD_LIBRARIES=/sw/ascent/gcc/6.4.0/lib64/libstdc++.a \
      ..

make -j32
```