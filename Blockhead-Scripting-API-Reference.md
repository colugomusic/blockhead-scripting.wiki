1. [Built-in variables](#built-in-variables)
1. [Built-in functions](#built-in-functions)

## Built-in variables

### `input`

The input buffer if there is one.

### `output`

The output buffer.

### progress

You can optionally set this variable to indicate the completion percentage of the script execution. Blockhead will read it periodically while executing the script for the purpose of updating the progress bar.

Set it to a number between 0.0 and 1.0.

### SR

The sample rate.

## Built-in functions

### `copy_buffer(source:buffer, destination:buffer)`

Copies the source buffer to the destination buffer.

If the source buffer has more channels or more frames than the destination buffer, the overflowing frames will be ignored.

### `get_frame(buffer:buffer, channel:number, frame:number) -> number`

Returns the value of the given frame.

Returns zero for any out-of-bounds access.

### `inverse_lerp(a:number, b:number, t:number) -> number`

Returns `(t - a) / (b - a)`.

### `pitch_to_freq(pitch:number) -> number`

Converts the pitch to a frequency.

The precise formula is `8.1758 * pow(2.0, pitch / 12.0)`.

### `run_process(path:string, [args:list])`

Run the external program at `path` with the given arguments. The argument list is optional.

### `set_frame(buffer:buffer, channel:number, frame:number, value:number)`

Sets the given frame to the given value.

Does nothing for any out-of-bounds access.