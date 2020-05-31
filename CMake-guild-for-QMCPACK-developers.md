# Refactor goal
Transit to modern CMake with clean organization.

# knowledge base
## Compiler
For a command line,
`gcc -g -O3 -o abc.x -DENABLE_ABC -DNX=1 -I/libhdf5/include a.cpp b.cpp c.cpp -L/libhdf5 -lhdf5`
| segments | attribute |
| --- | --- |
|`-g -O3 -o abc.x` | COMPILE_OPTIONS |
|`-DENABLE_ABC -DNX=1` | COMPILE_DEFINITIONS |
|`-I/libhdf5/include` | INCLUDE_DIRECTORIES |
|`a.cpp b.cpp c.cpp` | target source files |
|`-L/libhdf5 -lhdf5` | libraies. should be defined as targets. |

## target properties
## private/interface/public property attibute
private: used for compiling this target only

interface: used for compiling other targets depend on this target but not used inside this target.

public = private + public

# Folders
```shell
src/Platforms
    Message
    Utilities
    Particles
    QMCWavefunctions
    QMCHamiltonians
    QMCDrivers
    QMCApp
```
each top level folder is a self contained target.
```
SET(DEVICE_SRCS
    accelerators.cpp
)
ADD_LIBRARY(platform_device ${DEVICE_SRCS})
TARGET_INCLUDE_DIRECTORIES(platform_device INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}")
#provide -I src/Platforms to consumer outside Platforms

SUBDIRS(OpenMP)
TARGET_LINK_LIBRARIES(platform_device PRIVATE platform_omp)
#provide only -lplatform_omp but no INCLUDE_DIRECTORIES and COMPILE_DEFINITIONS propagation.
```

#