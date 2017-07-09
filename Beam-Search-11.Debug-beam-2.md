## what I've done so far
- changed beam_attention_decoder and remove output_projection, because caller is not expecting that.
- Enabled fast build = True for faster debug

## error
> tensorflow.python.framework.errors_impl.InvalidArgumentError: Incompatible shapes: [5] vs. [2]
- 5 is beam size
> log_perp_list.append(crossent * weight)
- this is the place

### facts
- happening after model creation

### questions
- what is [2]
- what is right shape of
  - crossent (5,)
  - weight (?, )
- How can I have debug point in this?
  - What is for loop size? = 10 beam_size?
  - wait I made beam_size=5?
  - where is weights coming from