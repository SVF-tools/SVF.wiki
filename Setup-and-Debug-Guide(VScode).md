1. Download [LLVM source code](https://github.com/llvm/llvm-project/releases/download/llvmorg-10.0.0/llvm-10.0.0.src.tar.xz)and Build from Source
<pre><code>mkdir LLVM-Build
cd LLVM-Build
cmake path/to/llvm/source/root
cmake --build .
</pre></code>

2. Download SVF
<pre><code>npm i --silent svf-lib --prefix ${HOME}</pre></code>

3. Download SVF-Example
<pre><code>git clone https://github.com/SVF-tools/SVF-example.git</pre></code>

4. Download [VSCode](https://code.visualstudio.com/download) and Set up Cmake Tool Extension
<pre>Download and install VSCode first
code SVF-Example
source ./env.sh
Download CMake Tools Extension
Cmake Configure
Select Tool Kits to LLVM Clang
Set ENV Environment DEBUG
Open code palette</pre>

5. Edit Setting.json
<pre>Open CMake Tool extension setting
Add build argument
-DSVF_DIR=${HOME}/node_modules/SVF/SVF-osx
-DLLVM_DIR=/your/llvm/build/Dir
</pre>

6. CMake and Build
<pre>Press start button or run<code>cmake .
build</code></pre>

7. Debug
<pre>Set breakpoints in the VSCode
F5 to Start</pre>
