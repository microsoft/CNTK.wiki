
## CNTK v.2.0 RC 2 Release Notes

The Microsoft Cognitive Toolkit is in the final set of enhancements before release of the production version of CNTK 2.0. We expect no breaking changes before the release of the production version, but we are eager to hear your feedback!

### CNTK Core: new and improved features

* Support for new operators:
  [pow](https://cntk.ai/pythondocs/cntk.ops.html#cntk.ops.pow),
  [sequence.reduce_max](https://cntk.ai/pythondocs/cntk.ops.sequence.html#cntk.ops.sequence.softmax), and
  [sequence.softmax](https://cntk.ai/pythondocs/cntk.ops.sequence.html#cntk.ops.sequence.reduce_max).
* New feature for Linux source builds:
  * GPU Direct RDMA support in distributed gradients aggregation (enabled through `./configure --gdr=yes`).
  * NCCL support for Python in V2 gradients aggregation
* Additional bug fixes and improvements, including:
  * Added API to set and get global tracing verbosity level.
  * Added a mechanism to preserve the local state of a distributed worker in the checkpoint.
  * Initial random seed can now be specified for the dropout and random sample nodes, the auto-generated seed value for these nodes is now worker-specific.
  * Progress writers now log changes in learning rates and momentum values.

### CNTK Python API

#### New and improved features

* Support for Python 3.6 for source and binary installation; see
  [setup instructions](https://github.com/Microsoft/CNTK/wiki/Setup-CNTK-on-your-machine).
* `UserMinibatchSource` now allows to write custom minibatch sources and pass them to the CNTK core.
  See [here](https://cntk.ai/pythondocs/extend.html#user-defined-minibatch-sources) for documentation.
* CNTK deterministic mode (`cntk.cntk_py.force_deterministic_algorithms()`) is
  working except for overlapped max pooling.
* Training session switched to distributed test evaluation and cross
  validation.

### CNTK C#/.NET Managed API

#### New and improved features

* New APIs: `class NDArrayView` and methods, `SetMaxNumCPUThreads()`, `GetMaxNumCPUThreads()`, `SetTraceLevel()`, `GetTraceLevel()`
* Memory and performance optimization.

The updated APIs are described in [this Wiki page](https://github.com/Microsoft/CNTK/wiki/CNTK-Library-Managed-API).

### CNTK NuGet package

A new set of NuGet Packages is provided with this Release. 

**IMPORTANT!** In Visual Studio *Manage Nuget Packages* Window change the default option *Stable Only* to *Include Prerelease*. Otherwise the packages will not be visible. The Package version should be ```2.0.0-rc2```.
