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
- __DONE__ what is [2] => batch size
- what is right shape of
  - crossent (5,)
  - weight (?, )
- __DONE__ let's think and have expected shape of weight, logit and target.
- __DONE__ loop size is 10, length of target defined by bucket, which is 10
- __DONE__ How can I have debug point in this?
  - __DONE__ What is for loop size? = 10 beam_size?
  - __DONE__ wait I made beam_size=5?
  - __DONE__ where is weights coming from
  - __DONE__ This is coming from (5, 10) one of bucket
- the function comment says weights = "[batch_size x num_decoder_symbols]"
  - but we see [beam_size * num_decoder_symbols]
  - let's try beam_search = False: (?, 6) ? = batch_size and 6 is num_vocab
  - beam_search=True: (5, 6) OR (?, 6)
     - batch_size=3 in config, __so this is wrong.__
     - let's check it's stacktrace

>        bucket_outputs, *_ = seq2seq(encoder_inputs[:bucket[0]],
>                                    decoder_inputs[:bucket[1]])
This is returning [beam_size, num_vocab]

## steps
- __DONE__ check actual outputs logic
  - __DONE__ cell_output is (?, 6) for the first time and (5, 6) 2nd time.
  - __DONE__ first tine inp (?, 2), cell_output (?, 6)
  - __DONE__ second time inp (5, 2), cell_output (5, 6)
  - __DONE__ my guess is loop_function should return same size prev, but returning beam_size base.
- __DONE__ identify loop_function
  - __DONE__ _extract_beam_search
- __DONE__ is this bug in loop_function
  - emb_prev  = tf.reshape(emb_prev ,[beam_size ,embedding_size])
  - so this is intentional
- __DONE__ let's check other loop_function?
  - not reshaping
- Or we should use different code path?
  - just found out [INF8225_Project/my_seq2seq.py at 3c012471740ffdc068118690d014c7e590702055 · XefPatterson/INF8225_Project](https://github.com/XefPatterson/INF8225_Project/blob/3c012471740ffdc068118690d014c7e590702055/seq2seq_tensorflow/neural_conversion_models/my_seq2seq.py#L176) is not reshaping.
  - let's have diff...