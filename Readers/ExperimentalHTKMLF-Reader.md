# Speech Reader
ExperimentalHTKMLFReader is a data reader that reads files typically associated with speech recognition tasks,
and specifically with the [Hidden Markov Model Toolkit (HTK)](http://htk.eng.cam.ac.uk/) suite of tools.
The reader can take as input two types of files, a list of feature files known in HTK parlance as an `scp`
file (“script” file), a label file known as `mlf` file (“model label file”) and an archive file.

ExperimentalHTKMLFReader relies on HTK defined formats of datasets, so we recommend to get familiar with HTK basics by using, e.g. [HTK Book](http://htk.eng.cam.ac.uk/docs/docs.shtml). 

The ExperimentalHTKMLFReader has the following configuration parameters:

* contextWindow, type: int array of size 1 (for symmetric context window) or size 2 (for asymmetric one), default: 1
* type, feature type, must be "real"
* labelType, for labels only, must be "category"
* scpFile
* mlfFile, mlfFileList
* phoneFile
* denlatTocFile
* precision, element type, float or double, default: float
* dim, feature dimensions, no default, required parameter
* labelDim: similar to labelType
* mlfFile, mlfFileList; one is required
* randomize, type: "auto" | "none" | INT
* readMethod, type: "none", "blockRandomize"; default: "blockRandomize"; must be "blockRandomize" if
  "randomize" is not "none"
* scpFile
* prefixPathInSCP
* nbruttsineachrecurrentiter; type: integer >= 1; legacy
* frameMode, type: Boolean, 
* verbosity, type: unsigned integer
* input, for HTK
* truncated, type: Boolean
* truncationLength, type: unsigned integer
* checkData: type: Boolean
* `labelDim`: type: unsigned integer; the total cardinality of the label set; please prefer to use `dim`
* `labelMappingFile`: type: file path, the path to a file which lists all the labels seen in the `mlf` file, one per line.
* prefetch, type: Boolean, default: true; whether to use pre-fetching at the minibatch level

## Configuration Options

### General

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|
| `readerType` | Yes | one of the supported CNTK readers | | Specifies the reader flavor to load (e.g., `ExperimentalHTKMLFReader`) |
| `precision` | No | `double`, `float` | `float` | Specifies the floating point precision of the input values |
| `frameMode` | No | Boolean | `true` | Whether data should be randomized and returned at the frame or sequence level. When set, input sequence are split into frames. If set, `truncated` needs to be `false`. |
| `truncated` | No | Boolean | `false` | This enables truncated back-propagation through time (BPTT). If set, `frameMode` needs to be `false`. |
| `truncationLength` | If `truncated` is set TODO vs. nbruttsineachrecurrentiter | Positive integer | | Specifies the truncation length in samples for BPTT. Ignored if `truncated` is `false`. |
| `checkData` | No | Boolean | `false` | Whether to filter out sequence of uneven (non-matching) length across all input streams |
| `verbosity` | No | Integer | `0`| Verbosity level [TODO describes which components this applies to at least] |
| `randomize` | No | `auto`, `none`, or integer | TODO | TODO |
| `readMethod` | No | `none` or `blockRandomize` | must be `blockRandomize` if `randomize` is not `none` | TODO |

<a name = "footnote1"><sup>1</sup></a> So, since `frameMode` defaults to `true`, you need to explicitly set it to `false` if you set `truncated` to `true`.

### HTK Data Deserializer

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|
| `contextWindow` | No | positive integer or pair of positive integers | 1 | A single integer is interpreted as a pair of the same integer. Specifies left and right size (first and second integer of the pair) of the context window in samples. |
| `dim` | Yes | | An integer that specifies the full feature vector dimension with the desired context window.<sup>[2](#footnote2)</sup> 

<a name = "footnote2"><sup>2</sup></a>
For example, if you had 72-dimensional features (24-dimensional filterbank features plus delta and delta-delta coefficients) and the network is designed to process a context window of 11 frames, the specified dimension should be 792. Note that only symmetric context windows are supported.

### MLF Data Deserializer

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|

<a name = "footnote1"><sup>1</sup></a> TODO point out different legacy randomization options

TODOs

* SCP files: only archive file format is supported.
* Writing
* Unsupported features of the old reader
   * `readMethod` cannot be `rollingWindow`
* rolling window
* HTKMLFReaders notes that only symmetric context windows are supported?
* ExperimentalHTKMLFReader: change checkData to default true [matching composite reader]?
* Rename to SpeechReader
