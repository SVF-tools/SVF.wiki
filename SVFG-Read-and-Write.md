# Introduction
The aim of SVFG read and write is to implement functions that will write a SVFG to a file and then read the SVFG back into memory from a file.

# Code location
The two functions (writeToFile and readFile) are located at [SVFG.cpp](https://github.com/SVF-tools/SVF/blob/master/lib/Graphs/SVFG.cpp) / [SVFG.h](https://github.com/SVF-tools/SVF/blob/master/include/Graphs/SVFG.h)

The current implementation is located in lukekoko's fork, under the branch [SVFG-rw](https://github.com/lukekoko/SVF/tree/SVFG-rw). 

Pull request: [PR](https://github.com/SVF-tools/SVF/pull/581)

# Text file format
The outputted SVFG will be in the follow file format. First the SVFG nodes are written.

`\_\_Nodes\_\_`

`SVFGNodeID: <id> >= <node type> >= MVER: {MRVERID: <id> MemRegion: pts{<pts> } MRVERSION: <version> MSSADef: <version>, pts{<pts> }} >= ICFGNodeID: <id>`

After the SVFG nodes are written, the SVFG edges are written.

`\_\_Edges\_\_`

`srcSVFGNodeID: <id> => dstSVFGNodeID: <id> >= <edge type> | MVER: {MRVERID: <id> MemRegion: pts{<pts> } MRVERSION: <version> MSSADef: <version>, pts{<pts> }}`

# Testing
To test we are using the diff test cases in the [Test-Suite](https://github.com/SVF-tools/Test-Suite). 
The following lines in CMakeLists.txt are the testcases for SVFG. [SVFG testcases](https://github.com/SVF-tools/Test-Suite/blob/7b4727daec2ef130defc717cfc7995ebe0dd9f01/CMakeLists.txt#L104-L110). We are also testing on crux-bc files [Crux bc testcases](https://github.com/SVF-tools/Test-Suite/blob/7b4727daec2ef130defc717cfc7995ebe0dd9f01/CMakeLists.txt#L139-L157). 

The current implementation is failing on the crux-bc dc.bc file. ([Link to CI/CD failing test](https://github.com/SVF-tools/SVF/runs/4590983604?check_suite_focus=true)).

## To test locally using the Test-suite.
1. Clone the [Test-Suite](https://github.com/SVF-tools/Test-Suite) into the root of SVF
2. Run `./build.sh debug`
3. cd into `Debug-build`
4. Run `ctest`

# VSCode settings for debugging
The following configuration is for running a SVFG write and read using VSCode's debugging.

```
{
    "name": "svfg write to file",
    "type": "cppdbg",
    "request": "launch",
    "program": "${workspaceFolder}/Debug-build/bin/wpa",
    "args": ["-fspta", "--write-svfg=svf.txt", "../../Test-Suite/test_cases_bc/crux-bc/dc.bc"],
    "stopAtEntry": false,
    "cwd": "${workspaceFolder}/Debug-build/bin",
    "environment": [],
    "externalConsole": false,
    "MIMode": "gdb",
    "setupCommands": [
        {
            "description": "Enable pretty-printing for gdb",
            "text": "-enable-pretty-printing",
            "ignoreFailures": true
        }
    ]
},
{
    "name": "svfg read file",
    "type": "cppdbg",
    "request": "launch",
    "program": "${workspaceFolder}/Debug-build/bin/wpa",
    "args": ["-fspta", "--read-svfg=svf.txt", "../../Test-Suite/test_cases_bc/crux-bc/dc.bc"],
    "stopAtEntry": false,
    "cwd": "${workspaceFolder}/Debug-build/bin",
    "environment": [],
    "externalConsole": false,
    "MIMode": "gdb",
    "setupCommands": [
        {
            "description": "Enable pretty-printing for gdb",
            "text": "-enable-pretty-printing",
            "ignoreFailures": true
        }
    ]
},
```
