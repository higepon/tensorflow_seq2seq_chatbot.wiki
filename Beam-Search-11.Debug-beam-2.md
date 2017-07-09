## what I've done so far
- changed beam_attention_decoder and remove output_projection, because caller is not expecting that.
- Enabled fast build = True for faster debug

## error
> tensorflow.python.framework.errors_impl.InvalidArgumentError: Incompatible shapes: [5] vs. [2]
- 5 is beam size
- what is 2?
> log_perps /= total_size
- this is the place