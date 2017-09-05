1 Install depot_tools
=====================
$ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git

$ export PATH="$PATH:/path/to/depot_tools"

2 Get the source code of Chrome
===============================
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

5 Set up the build (use gyp instead of gn)
==========================================
$ cd ~/chromium

$ echo { 'GYP_DEFINES': 'clang=1 fastbuild=1 component=shared_library clang_use_chrome_plugins=0 make_clang_dir=HOME_TO_LLVM_INSTALL' } > chromium.gyp_env

$ cd src

$ build/gyp_chromium

Edit file "out/Release/build.ninja" to add options for "lto"
(add -flto before "cflags" and "ldflags")

6 Build Chromium
================
ninja -C out/Release chrome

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