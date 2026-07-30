### Getting Started

We provide the following ways to build SVF from its source code:

<details>
<summary>(1) Build SVF using cmake (tested on both Ubuntu and MacOS)</summary>
<pre>
sudo apt install cmake gcc g++ libtinfo5 libz-dev libzstd-dev zip wget libncurses5-dev ##(If running on Ubuntu 20.04)
<code>
git clone https://github.com/SVF-tools/SVF.git</br>
cd SVF</br>
source ./build.sh</pre>
</code>

For Fedora Users (Tested on Fedora 44 x86):
```bash
sudo dnf install -y \
      cmake gcc-c++ git make unzip \
      zlib-ng-compat-devel libzstd-devel \
      ncurses-libs libxml2-devel curl tar gzip xz

git clone https://github.com/SVF-tools/SVF.git
cd SVF

source ./build.sh
```

</details>

<details>
<summary>(2) Build SVF using npm (tested on both Ubuntu and MacOS)</summary>
<pre><code>npm i svf-lib</pre></code>
</details>

<details>
<summary>(3) Build SVF using <a href="https://github.com/SVF-tools/SVF/wiki/Try-SVF-in-Docker">Docker</a> (Ubuntu OS)</summary>
<pre><code>docker pull svftools/svf:latest</br>
docker run -it svftools/svf:latest /bin/bash </br>
</code></pre> or
<pre><code>git clone https://github.com/SVF-tools/SVF.git</br>
cd SVF</br>
docker build -t "svf" .</code></pre>
</details>

<details>
<summary>(4) Set up SVF in <a href="https://code.visualstudio.com/download">VSCode</a> </summary> 
Following <a href="https://github.com/SVF-tools/SVF/wiki/Set-up-the-Debugging-Environment-for-SVF-in-VSCode"> here</a> or <a href="https://github.com/SVF-tools/SVF/wiki/Setup-and-Debug-Guide-(VScode)">here</a>
</details>

<details>
<summary>(5) <a href="https://github.com/SVF-tools/SVF/wiki/Setup-SVF-in-CLion">CLion</a></summary>
Follow the above link to another documentation page.
</details>

<details>
<summary>(6) Build SVF via Windows Linux Subsystem (WSL)</summary>
<p>
  Follow Microsoft's guide on <a href="https://docs.microsoft.com/en-us/windows/wsl/install-win10">how to install WSL</a> or <a href="https://code.visualstudio.com/docs/cpp/config-wsl"> Installing C++ and WSL in VSCode</a> if you are using VSCode.<br/>
  Once WSL is installed, simply run the <code>wsl</code> command to enter wsl and use either (1) or (2) to build SVF.<br/>
  <i>This has been tested with Windows v10.0.18363 + Ubuntu 18.04 LTS</i>
</p>
</details>

---

The above installation guide has been tested on OSX 10.10.3, Ubuntu 14.04, and Windows Linux Subsystem (WSL v10.0) but it should work on most Linux-based systems.
