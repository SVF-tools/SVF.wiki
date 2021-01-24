1.Download VSCode on both Ubuntu and MacOS from this [link](https://code.visualstudio.com/download)

2.Install svf-lib using npm (tested on both Ubuntu and MacOS) and Download the Example
<pre><code>npm i --silent svf-lib --prefix 
git clone https://github.com/SVF-tools/SVF-example.git
cd SVF-example
source ./env.sh
code .
<code></pre>

3.Set up Cmake Tool Extension
![CMake%20Tools.png](https://github.com/TalbenXu/SVF-example/blob/master/CMake%20Tools.png)
Select Tool Kits to LLVM Clang
Set ENV Variable to DEBUG
![Setting](https://github.com/TalbenXu/SVF-example/blob/master/Setting.png)

3.Add Cmake Arg, CMake, and Build
![BuildArgs](https://github.com/TalbenXu/CFG_Solver/blob/main/BuildArgs.png)

4.Debug
<pre>Set breakpoints in the VSCode
F5 to Start</pre>
