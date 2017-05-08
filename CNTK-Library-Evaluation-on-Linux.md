The CNTK Library on Linux is provided as C++ and Python library.

## Using C++
The usage pattern on Linux is the same as that on Windows.  
   
The evaluation library, `libCntk.Core`, can be found under `cntk/lib` in the CNTK binary package. If you build CNTK from source code, the `libCntk.Core` is available in the `lib` folder of the build directory. 

Any program using the evaluation library needs to link the libraries `libCntk.Core` and `libCntk.Math`, e.g.
```
-lCntk.Core-<VERSION> -lCntk.Math-<VERSION>
```
, and set the appropriate search path for these libraries. Please use the same build flavor (Debug/Release) and [the same compiler version](./Setup-CNTK-on-Linux#c-compiler) as the one used to create the libraries. The [Examples/Evaluation/CNTKLibraryCPPEvalCPUOnlyExamples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCPPEvalCPUOnlyExamples) and [Examples/Evaluation/CNTKLibraryCPPEvalGPUExamples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCPPEvalGPUExamples) in the CNTK source code illustrates the usage pattern in Linux. The [Makefile](https://github.com/Microsoft/CNTK/blob/master/Makefile) contains the target CNTKLIBRARY_CPP_EVAL_EXAMPLES showing how to build the example.

For details on the CNTK Library for evaluation, please refer to the [CNTK Library C++ Evaluation Interface](./CNTK-Library-Native-Eval-Interface) page in this wiki.

### Using Python
You can use Python to evaluate a pre-trained model. Examples can be found [here](./How-do-I-Evaluate-models-in-Python).

### Using Java

- The [JavaEvalTest](https://github.com/Microsoft/CNTK/tree/marhamil/java-bindings/bindings/java/JavaEvalTest) contains an example Java project that evaluates a CNN using the Java API. Please take heed that this API will be subject to change.

- Dont forget to point your Java compiler to the cntk.jar file created by the build.

- The Java bindings have been tested using OpenJDK 7. 