# Speech Reader
ExperimentalHTKMLFReader is a data reader that reads files typically associated with speech recognition tasks,
and specifically with the [Hidden Markov Model Toolkit (HTK)](http://htk.eng.cam.ac.uk/) suite of tools.
The reader can take as input two types of files, a list of feature files known in HTK parlance as an `scp`
file (“script” file), a label file known as `mlf` file (“model label file”) and archive file(s).

ExperimentalHTKMLFReader relies on HTK defined formats of datasets, so we recommend to get familiar with HTK basics by using, e.g. [HTK Book](http://htk.eng.cam.ac.uk/docs/docs.shtml). 

## Configuration Options

### General

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|
| `readerType` | Yes | one of the supported CNTK readers | | Specifies the reader flavor to load (here: `ExperimentalHTKMLFReader`) |
| `precision` | No | `double`, `float` | `float` | Specifies the floating point precision of the input values |
| `frameMode` | No | Boolean | `true` | Whether data should be randomized and returned at the frame or sequence level. When set, input sequence are split into frames. If set, `truncated` needs to be `false`. |
| `truncated` | No | Boolean | `false` | This enables truncated back-propagation through time (BPTT). If set, `frameMode` needs to be `false`.<sup>[1](#footnote1)</sup> |
| `truncationLength` | If `truncated` is set<sup>[2](#footnote1)</sup> | Positive integer | | Specifies the truncation length in samples for BPTT. Ignored if `truncated` is `false`. |
| `nbruttsineachrecurrentiter` | If `truncated` is set<sup>[2](#footnote2)</sup> | Positive integer | | TODO legacy TODO describe which one has priority |
| `checkData` | No | Boolean | `false` | Whether to filter out sequence of uneven (non-matching) length across all input streams |
| `verbosity` | No | Integer | `0`| Verbosity level [TODO describes which components this applies to at least] |
| `randomize` | No | `auto`, `none`, or integer | TODO | TODO |
| `readMethod` | No | `none` or `blockRandomize` | Must be `blockRandomize` if `randomize` is not `none` | Legacy parameter TODO |
| `prefetch` | No | Boolean | `true` | Whether to use pre-fetching at the minibatch level |

<a name = "footnote1"><sup>1</sup></a> So, since `frameMode` defaults to `true`, you need to explicitly set it to `false` if you set `truncated` to `true`.

<a name = "footnote2"><sup>2</sup></a> If `truncated` is set, either `nbruttsineachrecurrentiter` or `truncationLength` need to be set (preferably the latter, which also takes priority). 

### HTK Data Deserializer

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|
| `contextWindow` | No | positive integer or pair of positive integers | 1 | A single integer is interpreted as a pair of the same integer. Specifies left and right size (first and second integer of the pair) of the context window in samples. |
| `dim` | Yes | Positive integer | | An integer that specifies the full feature vector dimension with the desired context window.<sup>[3](#footnote3)</sup> |
| `type` | No | `real` | `real` | Feature type. Legacy parameter that must be `real`. |
| `scpFile` | Yes | Array of paths | | A list of SCP paths to be processed. The files should be HTK compatible files and must be specified in the “archive” format. The details of using an archive are described in [[HTKMLF Reader]]. |
| `prefixPathInSCP` | No | A path prefix | | A prefix to apply to the paths specified within the SCP files. |

<a name = "footnote3"><sup>3</sup></a>
For example, if you had 72-dimensional features (24-dimensional filterbank features plus delta and delta-delta coefficients) and the network is designed to process a context window of 11 frames, the specified dimension should be 792. Note that only symmetric context windows are supported.

### MLF Data Deserializer

| Parameter | Mandatory | Accepted values | Default value | Description |
|:----------|:---------:|-----------------|---------------|-------------|
| `type` | No | `category` | `category` | Label type. Legacy parameter that must be set `category`. |
| `dim` | If `labelDim` is not specified | Positive integer | | Total cardinality of the label set; preferred over `labelDim` |
| `labelType` | No | `category` | `category` | Label type. Legacy parameter that must be set to `category`. |
| `labelDim` | If `dim` is not specified | Positive integer | | Total cardinality of the label set; please prefer to use `dim` |
| `mlfFile` | If `mlfFileList` is not specified | Path | | Path to an HTK-style ```mlf``` file that contains the labels for all utterances specified in the ```scp``` file(s). |
| `mlfFileList` | If `mlfFile` is not specified | Array of paths | | Paths to HTK-style ```mlf``` file(s) that contains the labels for all utterances specified in the ```scp``` file(s). |
| `labelMappingFile` | Yes | Path | | Path to a file which lists all the labels seen in the ```mlf``` file, one per line. |

## TODOs

* Unsupported features / differences wrt. old reader
   * `readMethod` cannot be `rollingWindow`
   * SCP files: only archive file format is supported.
   * No lattices (but undocumented anyway)
   * Writing maybe?
* HTKMLFReaders notes that only symmetric context windows are supported?
* ExperimentalHTKMLFReader: change checkData to default true [matching composite reader]?
* Rename to SpeechReader
* Re-use more content  / explanations from HTKMLFReader, or at least point to it.
* Note: prefixPathInSCP not documented for original reader
* Note: mlfFileList not documented for original reader
* TODO phoneFile, denlatTocFile: also documented for original reader, just leave out
* TODO describe input parameter for HTK / MLF? only relevant for composition case?
* Reorder the items describe in each configuration section so that they are logical (e.g., mandatory first)
* TODO  the table for general options is too wide
