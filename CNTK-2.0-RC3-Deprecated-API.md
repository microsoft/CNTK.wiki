In [CNTK 2.0 RC 3](https://github.com/Microsoft/CNTK/releases/tag/v2.0.rc3) we have removed the API mentioned in the table below. All API were previously declared as deprecated. Also see what API are replacing the deprecated and removed ones.

| Removed API (was previously deprecated) | Replacement API | Comments|
|:---------:|:------------:|--------------|
|`Axis.end_static_axis()`|`Axis.new_leading_axis()`|Creates an `Axis` object representing a new leading static axis|
|Module `blocks`|Module `layers`|`blocks` module should not be imported separately anymore. Only import `layers` which includes `blocks`|
|`MinibatchData.value`|`asarray()`, `as_sequences()`, or `data`|Use `asarray()` or `as_sequences()` to get the data in numpy/scipy representation or `data` to get the opaque underlying `Value` object representation|
|`MinibatchSource` constructor parameters:<br>a) `randomization_window`, `sample_based_randomization_window`<br>b) `epoch_size`|Replacements for removed `MinibatchSource` constructor parameters:<br>a) `randomization_window_in_chunks` or `randomization_window_in_samples`<br>b) `max_samples` or `max_sweeps`||
|`cntk.future_value`<br>`cntk.ops.future_value`<br>`cntk.past_value`<br>`cntk.ops.past_value`|`cntk.sequence.future_value`<br>`cntk.ops.sequence.future_value`<br>`cntk.sequence.past_value`<br>`cntk.ops.sequence.past_value`||
|`cntk.placeholder_variable`<br>`cntk.ops.placeholder_variable`|`cntk.placeholder`<br>`cntk.ops.placeholder`||
|`cntk.set_default_device`<br>`cntk.device.set_default_device`|`cntk.try_set_default_device`<br>`cntk.device.try_set_default_device`||
|`cntk.layers.LayerStack`|`cntk.layers.For`||
|`cntk.logging.graph.output_function_graph`|`cntk.logging.graph.plot`||
|`Function.save_model`<br>`Function.restore_model`<br>`cntk.save_model`|`Function.save`<br>`Function.restore`<br>`Function.save`||