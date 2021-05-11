### Getting Started

We provide the following ways to build SVF from its source code:

<details>
<summary>(1) Build SVF using cmake (tested on both Ubuntu and MacOS)</summary>
<pre><code>git clone https://github.com/SVF-tools/SVF.git</br>
cd SVF</br>
source ./build.sh</pre></code>
</details>

<details>
<summary>(2) Build SVF using npm (tested on both Ubuntu and MacOS)</summary>
<pre><code>npm i svf-tools</pre></code>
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
<summary>(4) <a href="https://github.com/SVF-tools/SVF/wiki/Setup-and-Debug-Guide-(VScode)">VSCode</a></summary>
Follow the above link to another documentation page.
</details>

<details>
<summary>(5) <a href="https://github.com/SVF-tools/SVF/wiki/Setup-SVF-in-CLion">CLion</a></summary>
Follow the above link to another documentation page.
</details>

<details>
<summary>(6) Build SVF using NPM via Windows Linux Subsystem (WSL)</summary>
<p>
  Follow Microsoft's guide on <a href="https://docs.microsoft.com/en-us/windows/wsl/install-win10">how to install WSL</a>.<br/>
  Once WSL is installed the below lines can simply run from any windows command prompt at it will bind the necessary commands into WSL.<br/>
</p>
<pre><code>wsl
sudo apt-get update -y
sudo apt-get upgrade -y
sudo apt-get install clang -y
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt install nodejs -y
sudo apt install npm -y
sudo apt-get install cmake -y
sudo npm install svf-tools -g --unsafe-perm</code></pre>
<p>
  Once installed when in your working directory simply run the <code>wsl</code> command to enter wsl, then you can access the svf-tools commands.<br/>
  <i>This has been tested with Windows v10.0.18363 + Ubuntu 20.04 LTS</i>
</p>
</details>

---

The above installation guide has been tested on OSX 10.10.3 and Ubuntu 14.04, but it should work on most Linux-based systems.
