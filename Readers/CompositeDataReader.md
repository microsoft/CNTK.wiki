# Composition of Deserializers and Transforms
Starting from CNTK 1.5, we are moving away from the monolitic readers towards the more composable model that allows you to specify 
and compose input data of different formats. 

Before, each and every reader was responsible for different aspects of data reading, including but not limited to:
* Prefetching of bigger IO chunks into memory
* Reading/deserializing the data from chunks into in-memory representation
* Randomization of the whole corpus
* Transformation of input sequences/samples (i.e. Crop or Mean for images)
* Creation of minibatches for different modes (i.e. frame, sequence or truncated BPTT) with a layout that can be consumed by GPU 
* Prefetching of minibatches

Now the major pieces of the above functionality were moved to Core CNTK, so that to add a support for new input format it is enought to provide only deserializing part.

The composite data reader enables composition of data deserializers and transforms of supporting reader modules
(currently: [CNTK Text Format Reader](./CNTKTextFormat-Reader), [[Image reader]], and [[ExperimentalHTKMLF Reader]]).
It is implicitly being used when the reader configuration section includes the ```deserializers``` key to
describe the composition of several data deserializers.

The composite data reader acts as a factory for the new readers.
Its main responsibility is to read the configuration and create the corresponding set of deserializers, the
corpus descriptor, transforms, randomizer and packer, providing the following functionality:
* all input sequences are defined by the corpus descriptor,
* deserializers provide sequences according to the corpus descriptor,
* sequences can be transformed by the transformers applied on top of particular input streams,
* packer is used to pack randomized sequences into the minibatch.
The composite reader is currently also responsible for asynchronous prefetching of the minibatch data.

## Configuration Format

A reader configuration section to compose several data deserializers looks as follows:

    reader = [
        # Reader composition options (cf. below)

        deserializers=[
            <deserializerConfiguration1>:
            <deserializerConfiguration2>:
            ...
        ]
    ]

Each deserializer configuration is specified as:

    [   
        module="ReaderModuleName"   # Name of the external module (.dll or .so) where a particular deserializer is implemented
        type="DeserializerName"     # The type of the deserializer

        # There could be more deserializer-specific options in this section

        # Date deserializer input - describes a set of streams this deserializer produces.
        # It can be one (as in HTK) or many (as in CNTKTextFormat)
        input=[
            # The name of the input should correspond to the name of the corresponding input node
            InputName1=<inputConfiguration>
            InputName2=<inputConfiguration>
            ...
        ]
    ]

An input configuration contains input-specific options and, optionally, a list of transforms that should be applied to the input:

    [
        # Per-input data deserializer-specific options

        # Optionally a pipeline of transformations, to be implemented by data deserializer's reader module:
        transforms=[
           <transformationConfiguration1>:
           <transformationConfiguration2>:
           ...
        ]
    ]

Finally, transform configuration identify the transform type plus any transform-specific options:

    [
        type="TransformationName"
        # Plus transformation-specific options
    ]

## Configuration Options

### General

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|
| ```precision``` | No | ```double```, ```float``` | ```float``` | Specifies the floating point precision of the input values |
| ```frameMode``` | No | Boolean | ```false``` | Whether data should be randomized and returned at the frame or sequence level. When set, input sequence are split into frames. If set, ```truncated``` needs to be ```false```. |
| ```truncated``` | No | Boolean | ```false``` | This enables truncated back-propagation through time (BPTT). If set, ```frameMode``` needs to be ```false```. |
| ```truncationLength``` | If ```truncated``` is set | Positive integer | | Specifies the truncation length in samples for BPTT. Ignored if ```truncated``` is ```false```. |
| ```checkData``` | No | Boolean | ```true``` | Whether to filter out sequence of uneven (non-matching) length across all input streams |
| ```verbosity``` | No | Integer | ```0```| Verbosity level [TODO describes which components this applies to at least] |
| ```randomize``` | No | ```true```, ```false``` | ```true``` | Specifies whether the input should be randomized |
| ```randomizationWindow``` | No | Integer | Size of the dataset | Specifies the randomization range (in number of samples)<sup>[1](#footnote1)</sup> |
| ```multiThreadedDeserialization``` | No | Boolean | ```false``` | Whether to use multiple-threads when getting the sequence for each minibatch from the deserializers. |
| ```useLegacyRandomization``` | No | Boolean | ```false``` | When set, uses ```rand()``` and custom shuffle function, otherwise ```std::mt19937``` and ```std::shuffle``` |

<a name = "footnote1"><sup>1</sup></a> If no `randomizationWindow` is specified, the randomization range is set to be equal to the size of the dataset (i.e., the input is randomized across the whole dataset). `randomizationWindow` is ignored when `randomize` is set to ```false```.

### General Deserializer Configuration

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|
| ```module``` | Yes | Reader module name | | Specifies the reader module (DLL / SO) implementing the data deserializer |
| ```type``` | Yes | Deserializer name | | Specifies a data deserializer exposed by the given reader module |

### General Transform Configuration

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|
| ```type``` | Yes | Transform name | | Specifies a transform name exposed by the reader module implementing the data deserializer |

# Reader Modules with Composition and Transformation Support

* [[Image Reader]] (module: ```ImageReader```) exposes the data deserializer ```ImageDataDeserializer``` and transforms ```Crop```, ```Scale```, ```Color```, ```Intensity```, ```Mean```, and ```Transpose```.
* [[ExperimentalHTKMLF Reader]] (module ```ExperimentalHTKMLFReader```) exposes the data deserializers ```HTKDataDeserializer``` and ```MLFDataDeserializer```.
* [CNTK Text Format Reader](./CNTKTextFormat-Reader) (module ```CNTKTextFormatReader```) exposes the data deserializer ```CNTKTextFormatDeserializer```.

# Examples Configurations and Tests

* These end-to-end tests:
* https://github.com/Microsoft/CNTK/tree/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance
* https://github.com/Microsoft/CNTK/tree/master/Tests/EndToEndTests/Image/AlexNet
* And these unit tests:
* https://github.com/Microsoft/CNTK/blob/master/Tests/UnitTests/ReaderTests/Config/ImageAndTextReaderSimple_Config.cntk
* https://github.com/Microsoft/CNTK/blob/master/Tests/UnitTests/ReaderTests/Config/CNTKTextFormatReader/dense.cntk

# TODOs
* Rename this to data deserializer composition and transforms? (CompositeDataReader is implementation detail?)
* Try use single backtick instead 
