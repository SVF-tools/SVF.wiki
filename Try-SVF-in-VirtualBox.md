If you do not have acess to a Mac or Linux OS or if you just want to try SVF without going through the installation steps in your local machine, you can do so on VirtualBox with our VM image.

## 1. Download SVF image and Virtualbox
Please download our image [SVF.ova](http://corg-pluto.cse.unsw.edu.au/svf/SVF.ova)(~4GB) and a [VirtualBox](https://www.virtualbox.org/wiki/Downloads) with version 4.1.12 or newer to run the image.

## 2. Import the image into Virtualbox
An account is created with both its name and password set as "pta" under Ubuntu 12.04. The source code and compiled binaries are available under "/home/pta/svf" folder. We recommend you to allocate 16GB memory or more to the virtual machine

![vm1](https://github.com/unsw-corg/SVF/blob/gh-pages/images/vm1.png)

## 3. Setup SVF in the virtual machine
```
cd ~/svf
. ./setup
```

![vm2](https://github.com/unsw-corg/SVF/blob/gh-pages/images/vm2.png)

## 4. Run CPU2000 test cases using pointer analysis
```
cd ~/svf/tests/cpu2000/
./run_andersen.sh
./run_flowsensitive.sh
```

![vm3](https://github.com/unsw-corg/SVF/blob/gh-pages/images/vm3.png)
![vm4](https://github.com/unsw-corg/SVF/blob/gh-pages/images/vm4.png)


## 5. Run memory leak test cases using our source-sink analyzer SABER
```
cd ~/svf/tests
./runtest.h
```

![vm5](https://github.com/unsw-corg/SVF/blob/gh-pages/images/vm5.png)

