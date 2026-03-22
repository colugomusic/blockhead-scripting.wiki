# Overview

One thing to note right away is that scripts are executed entirely "offline" in a background thread, meaning there is no real-time safety requirement.

Scripts are allowed to run very slowly and may do much more work than you would be able to get away with in a traditional DSP system (but they must finish executing eventually.)

A script always needs to define one of these functions:

- `_process()`
- `_process_input()`

But not both.

If `_process_input()` is defined then the input audio coming from the lanes above the block region will be baked before the script is executed. The baked input is then available from the `_input` table (detailed below.)

The input and output buffers are always stereo (two audio channels).

# Foot Guns

1. There is currently no protection against writing an infinite loop, or doing other bad things that would cause the Lua VM to stall. If you do this then it will simply break Blockhead and you'll probably have to close and restart it.

2. Remember that Lua uses 1-based array indexing. To be consistent with Lua, Blockhead's scripting API also uses 1-based indexing, so the first frame of an audio buffer is indexed with 1, not 0. The left and right audio channels are indexed with 1 and 2 respectively.

# Built-in variables

## `_block` (table)

A table with the following fields:

- `beg`: Always exactly `1`. This is the index corresponding to the audio frame just after the left-hand edge of the script block (e.g. the first frame of the block.)
- `length`: The length of the block in audio frames, and also the index corresponding to the audio frame just before the right-hand edge of the script block (e.g. the final frame of the block.)

Note that the `_block` table should not be used to figure out the range of the input/output buffers which you should be reading from/writing to, as these buffers will often slightly overflow the left and right edges of the block.

Here is a diagram showing the distinction between the `_block` range and the `_output` buffer range:

<img width="480" height="294" alt="image" src="https://github.com/user-attachments/assets/a099281b-8a3d-443e-8bfb-0b6d8a92c88a" />

The range of the `_input` buffer is always equal to that of the `_output` buffer.

## `_channel_L` (number)

Always `1`.

## `_channel_R` (number)

Always `2`.

## Easing curves (integers) (Blockhead v0.48.0+)

These can be used as the `curve` argument to the `_ease()` function.

- `_ease_curve_back`
- `_ease_curve_quadratic`
- `_ease_curve_quartic`

## Easing modes (integers) (Blockhead v0.48.0+)

These can be used as the `mode` argument to the `_ease()` function.

- `_ease_mode_in`
- `_ease_mode_in_out`
- `_ease_mode_out`
- `_ease_mode_out_in`

## `_input` (table)

Only defined for `_process_input()` scripts.

If defined, it's a table with the following fields:

- `buffer`: The audio buffer.
- `buffer_beg`: The first frame of the buffer. This may be negative because in some situations Blockhead will begin rendering to the left of the left-hand block edge. Frame 1 always corresponds to the frame just after the left-hand edge of the block.
- `buffer_end`: The last frame of the buffer. This may overflow the right-hand edge of the block.
- `buffer_length`: `buffer_end - buffer_beg + 1`

The region specified by `buffer_beg` and `buffer_end` (inclusive) is the valid buffer region and should be filled with valid audio data (even the parts that fall outside the block bounds.)

## `_output` (table)

Always defined. It's a table with the same fields as the input table (above.)

## `_progress` (number)

You can optionally set this variable to indicate the completion percentage of the script execution. Blockhead will read it periodically while executing the script for the purpose of updating the progress bar.

Set it to a number between 0.0 and 1.0.

## `_SR` (number)

The sample rate.

# Workspace tempo variables (Blockhead v0.48.0+)

There are two standard library modules which activate workspace tempo information in the script. You can import these modules using the lines:

```lua
require('stdlib/tempo/ws-bpm')
require('stdlib/tempo/ws-tick')
```

Using either of these modules in the script will cause the script to re-execute in response to changes to the workspace tempo associated with the block.

Importing `ws-bpm` will activate the following variables:

- `_ws_bpm`
- `_ws_ticks_per_beat`

Importing `ws-tick` will activate the following variables:

- `_ws_tick`
- `_ws_tick_phase`

Blockhead automatically finds the associated workspace tempo by starting at the left-hand edge of the block and searching to the left for the nearest tempo guide on the workspace affecting the script block.

If `ws-bpm` is imported, the script will re-execute any time the associated tempo configuration changes changes (i.e. the size or timing configuration of the associated tempo guide)
If `ws-tick` is imported, the script will also re-execute any time the position of the associated tempo guide changes, relative to the position of the script block.

These variables will just hold a default value if:

- The associated module wasn't imported
- There is no tempo guide associated with the script block

## `_ws_bpm` (number)

The BPM of associated tempo guide.

Default: `120`

## `_ws_ticks_per_beat` (number)

The number of ticks for each beat (this is the middle slider on the tempo guide.)

Default: `4`

## `_ws_tick` (number)

The (0-based) tick index at the left-hand edge of the script block. For example if the left-hand edge of the associated tempo guide is 64 ticks to the left of the left-hand edge of the script block then this will be `64`.

Default: `0`

## `_ws_tick_phase` (number)

A number between `0.0...1.0` indicating the progress through the tick at the left-hand edge of the script block. For example if halfway between two ticks this would be `0.5`.

Default: `0.0`

# Built-in functions

All functions listed here can alternatively be called by passing a single table containing named arguments to the function. For example,
instead of:

```lua
_clamp(value, 0, 10)
```

You can instead write:

```lua
_clamp({
    value = value,
    low   = 0,
    high  = 10
})
```

## `_af_to_db(af:number) -> number`

Aliases: `_af2db`

Convert amplitude factor to decibels.

## `_block_bpm(beats:number) -> number` (Blockhead v0.48.0+)

Interprets the length of the script block as a bar, and returns the BPM assuming the given number of beats per bar.

## `_clamp(value:number, low:number, high:number) -> number`

If `value` is within `[low, high]`, returns `value`; otherwise returns the nearest boundary.

## `_copy_buffer(source:buffer, destination:buffer, [source_beg:integer], [source_end:integer], [destination_beg:integer], [source_channels:table], [destination_channels:table])`

Copies the source buffer to the destination buffer.

If a region is specified which overflows the edge of a buffer, the overflowing frames will be ignored.

Only `source` and `destination` are required. The other arguments are optional.

- `source_beg`: The start of the source region to copy. Default: `source.buffer_beg`
- `source_end`: The end of the source region to copy. Default: `source.buffer_end`
- `destination_beg`: The start of the destination region to copy the frames into. Default: `destination.buffer_beg`
- `source_channels`: A list of integers specifying the source channels to copy. Default: `{ _channel_L, _channel_R }`
- `destination_channels`: A list of integers specifying the destination channels to write into. Default: `{ _channel_L, _channel_R }`

Blockhead will try to "do the right thing" as much as possible in cases where optional arguments are omitted or channels don't match up, for example:

```lua
_copy_buffer({
    source = src,
    destination = dst,
    source_channels = { _channel_L }
})
```
This will copy the left channel of the source to both destination channels.

```lua
_copy_buffer({
    source = src,
    destination = dst,
    source_channels = { _channel_R, _channel_L }
})
```
This will swap the left and right channels.

```lua
_copy_buffer({
    source = src,
    destination = dst,
    destination_channels = { _channel_R }
})
```
This will copy the left channel of the source buffer to the right channel of the destination buffer. The right channel of the destination buffer will be unchanged.


## `_count_silent_frames_left(buffer:buffer) -> integer` (Blockhead v0.48.0+)

Returns the number of silent frames at the start of the buffer.

## `_count_silent_frames_right(buffer:buffer) -> integer` (Blockhead v0.48.0+)

Returns the number of silent frames at the end of the buffer.

## `_create_buffer(channel_count:integer, frame_count:integer) -> buffer`

Creates a temporary audio buffer with the given number of channels and frames. This buffer only exists during execution of the script.

## `_create_temporary_file_path([extension:string]) -> string`

Returns a file path which can be used as a temporary file. Does not actually create the file. The file extension is optional.

If a file exists at this path by the end of the script execution, it will be automatically deleted.

## `_db_to_af(db:number) -> number`

Aliases: `_db2af`

Convert decibels to amplitude factor.

## `_debug_log(...)`

Print any number of arguments to the debug log. The debug log can be opened by right-clicking on the Block and selecting "Open In Development Panel".

## `_ease(value:number, curve:integer, mode:integer, [back_strength:number]) -> number` (Blockhead v0.48.0+)

Easing function with various modes.

Valid `curve` values:

- `_ease_curve_back`
- `_ease_curve_quadratic`
- `_ease_curve_quartic`

Valid `mode` values:

- `_ease_mode_in`
- `_ease_mode_in_out`
- `_ease_mode_out`
- `_ease_mode_out_in`

The optional `back_strength` argument is only applied to `_ease_curve_back` curves.

## `_ease_in_out_quadratic(value:number) -> number` (Removed in Blockhead v0.48.0)

Easing function.

## `_ff_to_pitch(ff:number) -> number`

Aliases: `_ff2p`

Converts a frequency factor to a pitch offset, e.g.
- 0.5 -> -12
- 1.0 -> 0
- 2.0 -> +12

## `_find_program(name:string) -> string`

Searches your list of trusted directories for a program with the given name.

The program extension can be omitted. On Windows, files with '.exe', '.bat' or '.cmd' are matched.

Your list of trusted directories can be set up on the Scripts page in the settings dialog.

Raises a script error if the program can't be found.

## `_freq_to_pitch(freq:number) -> number`

Aliases: `_f2p`

Converts a frequency to a pitch using the formula:

`12 * (log(frequency / 8.1758) / log(2))`

## `_get_frame(buffer:buffer, channel:number, frame:number) -> number`

Returns the value of the given frame.

`frame` can be a real number, e.g. 5.5 will return the value halfway between 5 and 6 (linearly interpolated.)

Returns zero for any out-of-bounds access.

## `_inverse_lerp(a:number, b:number, t:number) -> number`

Returns `(t - a) / (b - a)`.

## `_is_silent(signal:buffer) -> bool`

Returns `true` if the entire buffer is silent.

## `_mix(input1:buffer, input2:buffer, x:number, output:buffer)`

Mixes the frames of the two input buffers together, writing the final values to the output buffer.

The argument `x` is a number between 0 and 1 denoting the crossfade between `input1` and `input2`. e.g.

- If `x == 0.0`: `input1` is fully heard and `input2` is silent.
- If `x == 0.5`: `input1` and `input2` are both played at half their original volume.
- If `x == 1.0`: `input1` is silent and `input2` is fully heard.

The number of channels and frames written will be however many channels and frames the output buffer has.

The range of frames written is from `output.beg` to `output.end`.

If either of the input buffers does not contain a required frame (because either the channel or the frame is out of bounds), then that frame will be treated as if it exists, but is silent.

## `_pitch_to_ff(pitch:number) -> number`

Aliases: `_p2ff`

Converts a pitch to the corresponding frequency factor, e.g.
- -12 -> 0.5
- 0   -> 1.0
- +12 -> 2.0

## `_pitch_to_freq(pitch:number) -> number`

Aliases: `_p2f`

Converts the pitch to a frequency.

The precise formula is `8.1758 * pow(2.0, pitch / 12.0)`.

## `_read_file_audio(path:string) -> buffer`

Reads the audio file at the given path and returns the resulting audio buffer. Supported file formats are wav, mp3, flac and wavpack.

## `_read_file_text(path:string) -> string`

Returns the contents of the text file as a string.

## `_run_process(path:string, [args:list])`

Run the external program at `path` with the given arguments. The argument list is optional.

## `_set_frame(buffer:buffer, channel:number, frame:number, value:number)`

Sets the given frame to the given value.

Does nothing for any out-of-bounds access.

## `_tanh(value:number) -> number`

Returns the hyperbolic tangent of `value`.

## `_to_mono(source:buffer) -> buffer`

Aliases: `_to_mono_mix`

Creates a new mono audio buffer by mixing all the channels of the source buffer.

## `_to_mono(source:buffer, channel:number) -> buffer`

Creates a new mono audio buffer from the given channel of the source buffer.

## `_window_linear(pos:number, beg:number, p1:number, p2:number, end:number)`

Window function.

`pos` should be a number between `beg` and `end`.

Returns a value between `0.0` and `1.0`.

<img width="275" height="207" alt="image" src="https://github.com/user-attachments/assets/1870b73e-32ae-43ec-b792-5f5875b6b71e" />

## `_wrap(a:number, b:number)`

Returns `a - b * floor(a / b)`

This is similar to Lua's `math.fmod` except it works properly for negative numbers (i.e. `_wrap(-4, 10)` will return 6 instead of -4)

## `_write_to_file(path:string, data:[buffer|string])`

Writes the given data to the given file path. If data is a buffer, writes a .wav file. If data is a string, writes a .txt file.
