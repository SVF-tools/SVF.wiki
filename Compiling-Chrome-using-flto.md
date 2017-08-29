1 Install depot_tools
=====================
$ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
$ export PATH="$PATH:/path/to/depot_tools"

2 Get the code
==============
$ mkdir ~/chromium
$ cd ~/chromium
$ fetch --nohooks chromium
$ cd src

3 Install additional build dependencies
=======================================
$ build/install-build-deps.sh

4 Run the hooks
===============
$ gclient runhooks

5 Setting up the build (use gyp instead of gn)
==============================================
Create a file named "chromium.gyp_env" above directory "src" and add the following to the file (replace the path to clang with your own path):
{ 'GYP_DEFINES': 'clang=1 fastbuild=1 component=shared_library clang_use_chrome_plugins=0 make_clang_dir=/home/ysui/llvm-3.8.0/llvm-3.8.0.obj/Release+Asserts/' }

run the following command:
$ build/gyp_chromium

Edit file "out/Release/build.ninja" to add options for "lto"
(add -flto before "cflags" and "ldflags")

6 Build Chromium
================
ninja -C out/Default chrome


The following links may be helpful:
https://chromium.googlesource.com/chromium/src/+/master/docs/clang.md
https://www.chromium.org/developers/gyp-environment-variables
http://mkollaro.github.io/2015/05/08/compiling-chromium-with-clang-and-icecc/