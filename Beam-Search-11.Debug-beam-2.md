## what I've done so far
- changed beam_attention_decoder and remove output_projection, because caller is not expecting that.
- Enabled fast build = True for faster debug

## error
> tensorflow.python.framework.errors_impl.InvalidArgumentError: Incompatible shapes: [5] vs. [2]
- 5 is beam size
> log_perps /= total_size
- this is the place

### questions
- what is [2]
- what is right shape of
  - log_perps (5,)
  - total_size (?, )