0 Install gold_plugin
=====================
Follow [this guide](https://github.com/SVF-tools/SVF/wiki/Install-LLVM-Gold-Plugin-on-Ubuntu)

1 Install depot_tools
=====================
```
$ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
$ export PATH="$PATH:/path/to/depot_tools"
```
2 Get the source code of Chrome
===============================
```
$ mkdir ~/chromium
$ cd ~/chromium
$ fetch --nohooks chromium
$ cd src
```
3 Install additional build dependencies
=======================================
```
$ build/install-build-deps.sh
```
4 Run the hooks
===============
```
$ gclient runhooks
```
5 Setting up the build (use gn)
===============================

5.1 Comment a few compiler options in config files to use local clang-4.0.0
===================================================

In "build/config/compiler/BUILD.gn", comment the following (clang-4.0.0 does not accept these two)
```
"-Wno-unused-lambda-capture" 
"-Wno-enum-compare-switch" 
"-Wno-tautological-unsigned-zero-compare" 
"-Wno-null-pointer-arithmetic"
"-Wno-tautological-constant-compare"
"-instcombine-lower-dbg-declare=0"
"cflags += [ "-no-canonical-prefixes" ]"
"-fno-omit-frame-pointer"
"-m64"
"-g0"
"cflags = [ "-fvisibility=hidden" ]"
"-Wheader-hygiene"
"-Wstring-conversion"
"-Wtautological-overlap-compare"
"-Werror"
"-Wall"
"-Wno-unused-variable"
"-Wno-missing-field-initializers"
"-Wno-unused-parameter"
```
In "build/config/posix/BUILD.gn", comment the following
```
ldflags += [ "-nostdlib++" ] at line 61
```

5.2 Create a build directory
============================
$ gn args out/Default

This will bring up an editor (vi/vim). Enter the following options:
```
is_debug = false
is_component_build = true
symbol_level = 0
enable_nacl = false
clang_base_path = "PATH_TO_LLVM_BUILD"
clang_use_chrome_plugins = false
clang_version = "4.0.0"
```

Then save and quit the editor (:wq). "Default" can be replaced by any
other name.

5.3 Add lto option (Optional)
=============================
Edit file "out/Default/toolchain.ninja" to add options for "lto"
```
"${cflags}" ==> "-flto ${cflags}"
"${ldflags}" ==> "-flto ${ldflags}"
```
6 Build Chromium
================
Please change to correponding ninja version at first line in "out/Default/build.ninja", e.g., "ninja_required_version = 1.5.1"
```
$ ninja -j 8 -C out/Default chrome
```

Browser benchmarks
==================
dromaeo http://dromaeo.com/

jetstream http://browserbench.org/JetStream/

kraken http://krakenbenchmark.mozilla.org/

litebrite https://testdrive-archive.azurewebsites.net/Performance/LiteBrite/

octane https://developers.google.com/octane/

peacekeeper http://peacekeeper.futuremark.com/

sunspider https://webkit.org/perf/sunspider/sunspider.html

wirple-bmark https://www.wirple.com/bmark/