# Versioned Staged Flow-Sensitive Points-To Analysis

*NOTE: this implementation is unstable and not production ready yet.*

## Usage

To use VSFS, use the `-vfspta` option.
```
$ wpa -vfspta program.bc
```

## Implementation improvements

* ~Supporting SVFG optimisation would improve performance. Planned for the (hopefully near) future.~ **[Implemented]**
* Propagation between versions can probably be ~~vastly~~ slightly improved. **[Has been improved]**
* A tailor-made data structure for the versioning phase would likely improve that phase's performance.