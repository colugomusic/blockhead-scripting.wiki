# Overview

One thing to note right away is that scripts are executed entirely "offline" in a background thread, meaning there is no real-time safety requirement.

Scripts are allowed to run very slowly and may do much more work than you would be able to get away with in a traditional DSP system (but they must finish executing eventually.)

A script always needs to define one of these functions:

- `process()`
- `process_input()`

But not both.

If `process_input()` is defined then the input audio coming from the lanes above the block region will be baked before the script is executed. The baked input is then available from the `input` table (detailed below.)

# Foot Guns

1. There is currently no protection against writing an infinite loop, or doing other bad things that would cause the Lua VM to stall. If you do this then it will simply break Blockhead and you'll probably have to close and restart it.

# Built-in variables

## `input` (table)

Only defined for `process_input()` scripts.

If defined, it's a table with the following fields:

- `buffer`: The audio buffer.
- `buffer_beg`: The first frame of the buffer. This may be negative because in some situations Blockhead will begin rendering to the left of the left-hand block edge. Frame zero always corresponds to the left-hand edge of the block.
- `buffer_end`: The end of the buffer. This may overflow the right-hand edge of the block.
- `buffer_length`: `buffer_end - buffer_beg`

The region specified by `buffer_beg` and `buffer_end` is the valid buffer region and should be filled with valid audio data (even the parts that fall outside the block bounds.)

## `output` (table)

Always defined. It's a table with the same fields as the input table (above.)

## `progress` (number)

You can optionally set this variable to indicate the completion percentage of the script execution. Blockhead will read it periodically while executing the script for the purpose of updating the progress bar.

Set it to a number between 0.0 and 1.0.

## `SR` (number)

The sample rate.

# Built-in functions

## `clamp(value:number, low:number, high:number)`

If `value` is within `[low, high]`, returns `value`; otherwise returns the nearest boundary.

## `copy_buffer(source:buffer, destination:buffer)`

Copies the source buffer to the destination buffer.

If the source buffer has more channels or more frames than the destination buffer, the overflowing frames will be ignored.

## `create_buffer(channel_count:integer, frame_count:integer) -> buffer`

Creates a temporary audio buffer with the given number of channels and frames. This buffer only exists during execution of the script.

## `create_temporary_file_path([extension:string]) -> string`

Returns a file path which can be used as a temporary file. Does not actually create the file. The file extension is optional.

If a file exists at this path by the end of the script execution, it will be automatically deleted.

## `find_program(name:string) -> string`

Searches your list of trusted directories for a program with the given name.

The program extension can be omitted. On Windows, files with '.exe', '.bat' or '.cmd' are matched.

Your list of trusted directories can be set up on the Scripts page in the settings dialog.

Raises a script error if the program can't be found.

## `get_frame(buffer:buffer, channel:number, frame:number) -> number`

Returns the value of the given frame.

`frame` can be a real number, e.g. 5.5 will return the value halfway between 5 and 6 (linearly interpolated.)

Returns zero for any out-of-bounds access.

## `inverse_lerp(a:number, b:number, t:number) -> number`

Returns `(t - a) / (b - a)`.

## `pitch_to_freq(pitch:number) -> number`

Converts the pitch to a frequency.

The precise formula is `8.1758 * pow(2.0, pitch / 12.0)`.

## `read_file_audio(path:string) -> buffer`

Reads the audio file at the given path and returns the resulting audio buffer. Supported file formats are wav, mp3, flac and wavpack.

## `read_file_text(path:string) -> string`

Returns the contents of the text file as a string.

## `rng() -> number`

Returns a random number between 0.0 and 1.0.

## `rng_seed(seed:integer) -> number`

Sets the seed for the random number generator.

## `run_process(path:string, [args:list])`

Run the external program at `path` with the given arguments. The argument list is optional.

## `set_frame(buffer:buffer, channel:number, frame:number, value:number)`

Sets the given frame to the given value.

Does nothing for any out-of-bounds access.

## `wrap(a:number, b:number)`

Returns `a - b * floor(a / b)`

This is similar to Lua's `math.fmod` except it works properly for negative numbers (i.e. `wrap(-4, 10)` will return 6 instead of -4)

## `write_to_file(path:string, data:[buffer|string])`

Writes the given data to the given file path. If data is a buffer, writes a .wav file. If data is a string, writes a .txt file.