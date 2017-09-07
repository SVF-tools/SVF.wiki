## Install Gold Plugin on Ubuntu
LLVM Gold Plugin is a link-time optimizer can generate whole program bit code file for interprocedural program analysis. Its official site can be found [here](http://llvm.org/docs/GoldPlugin.html).

The following installation guide has been tested on Ubuntu 14.04, but it should work on most Linux-based systems.

1) Library requirements
```
sudo apt-get install linux-headers-$(uname -r) git g++ gcc cmake bash csh gawk automake libtool bison flex libncurses5-dev
```
Check 'makeinfo -v'. If 'makeinfo' does not exist

```
sudo apt-get install apt-file texinfo texi2html
sudo apt-file update
sudo apt-file search makeinfo
```

2) Download binutils source code
```
cd ~
git clone --depth 1 git://sourceware.org/git/binutils-gdb.git binutils
```

3) Build binutils
```
mkdir build
cd build
../binutils/configure --enable-gold --enable-plugins --disable-werror
make
```

4) Download [LLVM-4.0.0](http://llvm.org/releases/4.0.0/llvm-4.0.0.src.tar.xz), [clang-4.0.0](http://llvm.org/releases/4.0.0/cfe-4.0.0.src.tar.xz). Unzip the LLVM and Clang source files
```
cd ~
tar xf llvm-4.0.0.tar.xz
tar xf cfe-4.0.0.tar.xz
mv cfe-4.0.0.src llvm-4.0.0.src/tools/clang
```

5) Modify gold-plugin.cpp to make clang generate bitcode
```
vi llvm-4.0.0.src/tools/gold/gold-plugin.cpp
add a new line between line 235 and 236: "TheOutputType = OT_SAVE_TEMPS;"
```

6) Create your target build folder and make
```
mkdir llvm-4.0.0.obj
cd llvm-4.0.0.obj
cmake ../llvm-4.0.0.src -DLLVM_BINUTILS_INCDIR="PATH_TO_binutils_SRC/include" 
(or "cmake -D CMAKE_BUILD_TYPE:STRING=Debug ../llvm-4.0.0.src -DLLVM_BINUTILS_INCDIR="PATH_TO_binutils_SRC/include"" for debug version)
make -j8  
```


7) Backup ar, nm, ld and ranlib
```
cd ~
mkdir backup
cd /usr/bin/
cp ar ~/backup/
cp nm ~/backup/
cp ld ~/backup/
cp ranlib ~/backup/
```

8) Replace ar, nm, ld and ranlib
```
cd /usr/bin/
sudo cp ~/build/binutils/ar ./
sudo rm nm
sudo cp ~/build/binutils/nm-new ./nm
sudo cp ~/build/binutils/ranlib ./
sudo cp ~/build/gold/ld-new ./ld
```

9) install LLVMgold.so to /usr/lib/bfd-plugins
```
cd /usr/lib
sudo mkdir bfd-plugins
cd bfd-plugins
sudo cp ~/llvm-4.0.0.obj/Release+Asserts/lib/LLVMgold.so ./
sudo cp ~/llvm-4.0.0.obj/Release+Asserts/lib/libLTO.so ./
```

10) export environment variables
```
export CC="~/llvm-4.0.0.obj/Release+Asserts/bin/clang -flto -g"
export CXX="~/llvm-4.0.0.obj/Release+Asserts/bin/clang++ -flto -g"
export RANLIB=/bin/true
```
