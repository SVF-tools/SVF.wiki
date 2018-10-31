**NOTE**: this is tested on Ubuntu 18.04, but it should work for all the other Linux distributions/versions.
TODO: test on Mac OS.

# A Sample External Tool
Assume [`wpa.cpp`](https://github.com/SVF-tools/SVF/blob/master/tools/WPA/wpa.cpp) is an external CPP file written by an SVF library user (NOTE: wpa.cpp is actually [a builtin SVF tool](https://github.com/SVF-tools/SVF/blob/master/tools/WPA/wpa.cpp), we only use this to demonstrate how to use SVF as a library ).
```c++
#include "WPA/WPAPass.h"

#include <llvm-c/Core.h> // for LLVMGetGlobalContext()
#include <llvm/Support/CommandLine.h>	// for cl
#include <llvm/Support/FileSystem.h>	// for sys::fs::F_None
#include <llvm/Bitcode/BitcodeWriterPass.h>  // for bitcode write
#include <llvm/IR/LegacyPassManager.h>		// pass manager
#include <llvm/Support/Signals.h>	// singal for command line
#include <llvm/IRReader/IRReader.h>	// IR reader for bit file
#include <llvm/Support/ToolOutputFile.h> // for tool output file
#include <llvm/Support/PrettyStackTrace.h> // for pass list
#include <llvm/IR/LLVMContext.h>		// for llvm LLVMContext
#include <llvm/Support/SourceMgr.h> // for SMDiagnostic
#include <llvm/Bitcode/BitcodeWriterPass.h>		// for createBitcodeWriterPass

using namespace llvm;
using namespace std;

static cl::opt<std::string> InputFilename(cl::Positional,
        cl::desc("<input bitcode>"), cl::init("-"));


int main(int argc, char ** argv) {

    int arg_num = 0;
    char **arg_value = new char*[argc];
    std::vector<std::string> moduleNameVec;
    analysisUtil::processArguments(argc, argv, arg_num, arg_value, moduleNameVec);
    cl::ParseCommandLineOptions(arg_num, arg_value,
                                "Whole Program Points-to Analysis\n");

    SVFModule svfModule(moduleNameVec);

    WPAPass *wpa = new WPAPass();
    wpa->runOnModule(svfModule);

    svfModule.dumpModulesToFile(".wpa");

    return 0;
}
```

Make sure SVF is installed inside the default $PREFIX directory in Linux/Mac OS: `/usr/local` or use the orignial SVF header folders.

## Use llvm-config
It is required that `llvm-config` used for the external tool is the same version that compiles SVF.
```
clang++ -fno-rtti -I /usr/local/include/svf wpa.cpp -o wpa.out -lLLVMSvf -lLLVMCudd `llvm-config --libs --system-libs`
```
Here:
- `-fno-rtti`: SVF itself (and maybe also the underlying LLVM library) is built with this option;
- `-I /usr/local/include/svf`: SVF headers are installed inside `$PREFIX/include/svf` directory;
- `-lLLVMSvf -lLLVMCudd`: links the `/usr/local/lib/libLLVMSvf.a` and `/usr/local/lib/libLLVMCudd.a`;
- `llvm-config -ldflags --libs --system-libs`: link with ALL possible libraries

NOTE: The order of "-lLLVMSvf -lLLVMCudd \`llvm-config --libs --system-libs\`" should be preserved, otherwise it may cause linker error.

Now we have a `wpa.out` tool based on SVF library.

If we would like to link with the SVF shared library `Svf.so`, we can use
```
clang++ -fno-rtti -I /usr/local/include/svf wpa.cpp -o wpa.out /usr/local/lib/Svf.so -lLLVMCudd `llvm-config --libs --system-libs`
```

## CMake Based Build
More conventionally, we can manage building `wpa.cpp` with CMake (out of LLVM source code).
```
$ tree SVF-example
SVF-example
├── CMakeLists.txt
└── tools
    ├── CMakeLists.txt  
    └── wpa.cpp     # external tool
```

Where the top level `CMakeLists.txt` is like:
```cmake
cmake_minimum_required(VERSION 3.4.3)

    # set LLVM flags/definitions
    if (DEFINED ENV{LLVM_DIR})
        # We need to match the build environment for LLVM:
        # In particular, we need C++11 and the -fno-rtti flag
        # set(CMAKE_CXX_STANDARD 11)
        if(CMAKE_BUILD_TYPE MATCHES "Debug")
                set(CMAKE_CXX_FLAGS "-O0 -fno-rtti")
        else()
                set(CMAKE_CXX_FLAGS "-O3 -fno-rtti")
        endif()

        find_package(LLVM REQUIRED CONFIG)
        
        list(APPEND CMAKE_MODULE_PATH "${LLVM_CMAKE_DIR}")
        include(AddLLVM)

        add_definitions(${LLVM_DEFINITIONS})
        include_directories(${LLVM_INCLUDE_DIRS})

    else()
        message(FATAL_ERROR "\
WARNING: The LLVM_DIR var was not set (required for an out-of-source build)!\n\
Please set this to environment variable to point to the LLVM build directory\
(e.g. on linux: export LLVM_DIR=/path/to/llvm/build/dir)")
    endif()

# include SVF header directory
include_directories(/usr/local/include/svf)

add_subdirectory(tools)
```
And `tools/CMakeLists.txt` is like:
```cmake
add_executable( wpa wpa.cpp )
# set all the required libraries, this should also include ALL the dependencies that LLVMSvf.a requires
# for now, always include the below components in order to satisfy the linker
# Please append the components if you have other LLVM library dependencies
llvm_map_components_to_libnames(llvm_libs bitwriter core ipo irreader instcombine instrumentation target linker analysis scalaropts support )
target_link_libraries( wpa LLVMSvf LLVMCudd ${llvm_libs} )
# set output binary position
set_target_properties( wpa PROPERTIES
                       RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin )
```

Just like [building SVF with CMake](https://github.com/SVF-tools/SVF/wiki/Setup-Guide-(CMake)), we need to export LLVM_DIR environment to the directory that contains `LLVMConfig.cmake` or `LLVM-Config.cmake` in advance; this directory is usually `/usr/lib/llvm-7/lib` if we install from package managers such as apt-get on Ubuntu, or `/usr/local/lib/cmake/llvm` if we build LLVM from source code with CMake with default install PREFIX directory. Again, this directory should be the same as the one that we exported when building SVF. 
