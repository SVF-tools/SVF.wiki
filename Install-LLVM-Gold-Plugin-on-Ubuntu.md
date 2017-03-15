##Install Gold Plugin on Ubuntu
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

4) Download LLVM source code (we use LLVM-3.8.0 here, but it should work for other versions of LLVM)
```
cd ~
mkdir llvm
cd llvm
wget http://llvm.org/releases/3.8.0/llvm-3.8.0.src.tar.gz
tar -xzvf llvm-3.8.0.src.tar.gz
rm llvm-3.8.0.src.tar.gz
```
5) Download Clang source code
```
cd llvm-3.8.0.src/tools/
wget http://llvm.org/releases/3.8.0/cfe-3.8.0.src.tar.gz
tar -xzvf cfe-3.8.0.src.tar.gz
mv cfe-3.8.0.src clang
rm cfe-3.8.0.src.tar.gz
```

6) Download compiler-rt source code
```
cd ../projects/
wget http://llvm.org/releases/3.8.0/compiler-rt-3.8.0.src.tar.gz
tar -zxvf compiler-rt-3.8.0.src.tar.gz
mv compiler-rt-3.8.0.src compiler-rt
rm compiler-rt-3.8.0.src.tar.gz
```

7) Modify gold-plugin.cpp to make clang generate bitcode
```
cd ~/llvm/llvm-3.8.0.src/tools/gold
gedit gold-plugin.cpp
add a new line between line 188 and 189: "TheOutputType = OT_SAVE_TEMPS;"
```

8) Build llvm with gold-plugin
```
cd ~/llvm
mkdir build
cd build
../llvm-3.8.0.src/configure --with-binutils-include="PATH_TO_binutils_SRC/include"
make -j4
```

9) Backup ar, nm, ld and ranlib
```
cd ~
mkdir backup
cd /usr/bin/
cp ar ~/backup/
cp nm ~/backup/
cp ld ~/backup/
cp ranlib ~/backup/
```

10) Replace ar, nm, ld and ranlib
```
cd /usr/bin/
sudo cp ~/build/binutils/ar ./
sudo rm nm
sudo cp ~/build/binutils/nm-new ./nm
sudo cp ~/build/binutils/ranlib ./
sudo cp ~/build/gold/ld-new ./ld
```

11) install LLVMgold.so to /usr/lib/bfd-plugins
```
cd /usr/lib
sudo mkdir bfd-plugins
cd bfd-plugins
sudo cp ~/llvm/build/Release+Asserts/lib/LLVMgold.so ./
sudo cp ~/llvm/build/Release+Asserts/lib/libLTO.so ./
```

12) export environment variables
```
export CC="~/llvm/build/Release+Asserts/bin/clang -flto -g"
export CXX="~/llvm/build/Release+Asserts/bin/clang++ -flto -g"
export RANLIB=/bin/true
```
