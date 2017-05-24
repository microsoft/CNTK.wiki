In [CNTK 2.0 RC 3](https://github.com/Microsoft/CNTK/releases/tag/v2.0.rc3) we have removed the API mentioned in the table below. All API were previously declared as deprecated. Also see what API are replacing the deprecated and removed ones.

| Removed API (was previously deprecated) | Replacement API | Comments|
|:---------:|:------------:|--------------|
|`Axis.end_static_axis()`|`Axis.new_leading_axis()`|Creates an `Axis` object representing a new leading static axis|
|Module `blocks`|Module `layers`|`blocks` module should not be imported separately anymore. Only import `layers` which includes `blocks`|
|`MinibatchData.value`|`asarray()`, `as_sequences()`, or `data`|Use `asarray()` or `as_sequences()` to get the data in numpy/scipy representation or `data` to get the opaque underlying `Value` object representation|
|`MinibatchSource` constructor parameters: `randomization_window`, `sample_based_randomization_window`|Replacements for removed `MinibatchSource` constructor parameters: `randomization_window_in_chunks` or `randomization_window_in_samples`||
|`MinibatchSource` constructor parameter `epoch_size`|Replacements for removed `MinibatchSource` constructor parameter: `max_samples` or `max_sweeps`||
|`cntk.future_value`|`cntk.sequence.future_value`||
|`cntk.ops.future_value`|`cntk.ops.sequence.future_`||
|`cntk.past_value`|`cntk.sequence.past_value`||
|`cntk.ops.past_value`|`cntk.ops.sequence.past_value`||
|`cntk.placeholder_variable`|`cntk.placeholder`||
|`cntk.ops.placeholder_variable`|`cntk.ops.placeholder`||
|`cntk.set_default_device`|`cntk.try_set_default_device`||
|`cntk.device.set_default_device`|`cntk.device.try_set_default_device`||
|`cntk.layers.LayerStack`|`cntk.layers.For`||
|`cntk.logging.graph.output_function_graph`|`cntk.logging.graph.plot`||
|`Function.save_model`|`Function.save`||
|`Function.restore_model`|`Function.restore`||
|`cntk.save_model`|`Function.save`||



