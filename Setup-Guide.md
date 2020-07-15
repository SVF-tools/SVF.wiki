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
<pre><code>sudo npm install svf-tools -g --unsafe-perm</pre></code>
</details>

<details>
<summary>(3) Build SVF using <a href="https://github.com/SVF-tools/SVF/wiki/Try-SVF-in-Docker">Docker</a></summary>
<pre><code>git clone https://github.com/SVF-tools/SVF.git</br>
cd SVF</br>
docker build -t "svf" .</code></pre>
</details>

<details>
<summary>(4) <a href="https://github.com/SVF-tools/SVF/wiki/Setup-SVF-in-CLion">CLion</a></summary>
Follow the above link to another documentation page.
</details>

The above installation guide has been tested on OSX 10.10.3 and Ubuntu 14.04, but it should work on most Linux-based systems.
