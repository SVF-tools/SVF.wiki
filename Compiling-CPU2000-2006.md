1 Install Gold-Plugin
=====================

1.1 CPU2000
=====================

1) Put [cpu2000-flto.cfg](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/cpu2000-flto) file into folder $CPU2000_HOME/config

2) Analyze CPU2000 to generate bc files
```
cd $CPU2000_HOME
. ./shrc
rm -rf benchspec/CINT2000/*/exe/
rm -rf benchspec/CFP2000/*/exe/
runspec  --action=run --config=cpu2000-flto --tune=base --size=test --iterations=1 --noreportable all
```

3) Collect bc files
```
cd $CPU2000_HOME
mkdir llvm-4.0.0.opt.bcs
find . -name *.opt.bc -exec cp {} llvm-4.0.0.opt.bcs/ \;
```

4) Rename *.bc ==> *.orig
```
for f in *.opt.bc; do
mv "$f" "$(basename "$f" .opt.bc).orig"
done
```

5) Print out command line to run a specific exe for a benchmark
```
cd benchspec/CINT2000/252.eon/run/00000001/
specinvoke -n
```


1.2 CPU2006
=====================

1) Put [cpu2006-flto.cfg](https://github.com/SVF-tools/SVF-doxygen/blob/master/wiki/cpu2006-flto) file into folder $CPU2006_HOME/config

2) Analyze CPU2006 to generate bc files
```
cd $CPU2000_HOME
. ./shrc
rm -rf benchspec/CPU2006/*/exe/
runspec  --action=run --config=cpu2006-flto --tune=base --size=test --iterations=1 --noreportable all
```
