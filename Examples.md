The 'Examples' folder contains demos and examples to get started with CNTK.
The examples are structured by topic into Image, Speech, Text and Other.
The individual folders contain on the first level at least one self-contained example.
These cover different types of networks including FF, CNN, RNN and LSTM.
Further examples for each category are provided in the corresponding Miscellaneous subfolder.
Each folder contains a Readme file that explains how to run the example on Windows and Linux. 
How to run the examples on Philly (https://philly) is explained in the Philly portal wiki 
(Philly is an internal GPU cluster for Microsoft production runs).

The examples shown in the table below provide a good introduction to CNTK.
Please refer to the Readme file in the corresponding repository folder for further details (you can use the links in the table below to get to the corresponding Readme).

|Folder                   | Domain                                           | Network types   |
|:------------------------|:-------------------------------------------------|:----------------|
|[Other/Simple2d](https://github.com/Microsoft/CNTK/blob/master/Examples/Other/Simple2d/README.md) | Synthetic 2d data | FF (CPU and GPU)
|[Speech/AN4](https://github.com/Microsoft/CNTK/blob/master/Examples/Speech/AN4/README.md) | Speech data (CMU AN4) | FF and LSTM
|[Image/GettingStarted](https://github.com/Microsoft/CNTK/blob/master/Examples/Image/GettingStarted/README.md) | Image data (MNIST handwritten digit recognition) | CNN 
|[Text/PennTreebank](https://github.com/Microsoft/CNTK/blob/master/Examples/Text/PennTreebank/README.md) | Text data (penn treebank) | RNN
|[Text/ATIS](https://github.com/Microsoft/CNTK/blob/master/Examples/Text/ATIS/README.md) | Language understanding task (ATIS) | LSTM
|[SequenceToSequence/CMUDict](https://github.com/Microsoft/CNTK/blob/master/Examples/SequenceToSequence/README.md) | Letter-to-sound (CMUDict) | Sequence -to-sequence


The best way to learn about the CNTK Python API currently is to look at the following examples in the [CNTK clone root]/bindings/python/examples directory:

- [MNIST](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/MNIST/SimpleMNIST.py): A fully connected feed-forward model for classification of MNIST images. (follow the instructions in Examples/Image/DataSets/MNIST/README.md)

- [CifarRest](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/CifarResNet/CifarResNet.py): An image classification ResNet model for training on the CIFAR image dataset. (follow the instructions in Examples/Image/DataSets/CIFAR-10/README.md to get the CIFAR dataset and convert it to the CNTK supported format)

- [SequenceClassification](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/SequenceClassification/SequenceClassification.py): An LSTM sequence classification model for text data.

- [Sequence2Sequence](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/Sequence2Sequence/Sequence2Sequence.py): A sequence to sequence grapheme to phoneme translation model that trains on the CMUDict corpus.

- [NumpyInterop](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/NumpyInterop/FeedForwardNet.py) – numpy interop example showing how to train a simple feed-forward network with training data fed using numpy arrays.

- [Language Understanding](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/LanguageUnderstanding/LanguageUnderstanding.py) – Language Understanding.
