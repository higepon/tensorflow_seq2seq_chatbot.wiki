## Seq2Seq RL Chatbot implementation notes
### Links
- [[Algorithm for Reinforcement Learning]]

### See if RL works with medium model 2018/04/21
- Log 1: what specific output am I working on right now?
  - Training result graphs with medium sized model and dataset.
  - The model should not become deterministic.
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - Refactoring
    - Make RL function work with other models.
    - Refactor cleanup method.
    - Rename RL function
    - Make test_tweets_small work with other datasets.
- Log 3: a record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
  - tested with the following parameter, the model was probably too large. It was slow to converge.
    > [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 1024), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'master'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '1pHnOuT_7JjD1TS8VQ4KN9oUiblBIABXJ'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 3), ('num_train_steps', 3000), ('num_units', 1024), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 100000)]
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)
　　　- this looks better and should test again if it converges.
   -  <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium/a.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium/b.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium/c.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium/d.png" width="250">
   - > [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'master'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '1pHnOuT_7JjD1TS8VQ4KN9oUiblBIABXJ'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 2), ('num_train_steps', 936), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
  - with more iterations on RL
    - still looks good
    - <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_small4/a.png" width="250">
  - __HERE__ Running more iterations and compare it with normal case
    - RL case
      - > [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'master'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '1pHnOuT_7JjD1TS8VQ4KN9oUiblBIABXJ'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 2), ('num_train_steps', 6240), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
      - <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium2/a.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium2/b.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium2/c.png" width="250">
  - __TODO__ compare above with normal training.

### Fix msec/data issue 2018/04/24
- Log 1: what specific output am I working on right now?
  - msec/data graphs increase on every iteration, there's a chance it's a bug. So we have to investigate.
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - Run small loop of RL and check.
  - log more what's increasing
  - Observations save() and data iterator was the cause
    - > iterator_ops.py:352: UserWarning: An unusually high number of `Iterator.get_next()` calls was detected. This often indicates that `Iterator.get_next()` is being called inside a training loop, which will cause gradual slowdown and eventual resource exhaustion. If this is the case, restructure your code to call `next_element = iterator.get_next()` once outside the loop, and use `next_element` as the input to some computation that is invoked inside the loop.
  warnings.warn(GET_NEXT_CALL_WARNING_MESSAGE)
- Log 3: a record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
  - It was actually a really bad issue, I should not have used get_next every iteration. get_next returns get_next op in graph. So run(next_op) actually returns the next dataset. By fixing this. I saw flat msec/data graph.
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)

#### Fix iterator.get_next issue

### ideas & concerns
- msec/data is still wrong. we should fix.
- log policy entropy
- limit iteration to see if the learning works.

### log template
- Log 1: what specific output am I working on right now?
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
- Log 3: a record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)


## History
- [[logs0:old]]
- [[logs1:Use easy tf log]]
- [[logs2:Revisit auth on PyDrive]]
- [[logs3:How to save model]]
- [[logs4:See if RL framework is working]]
- [[logs5:Consolidate logs]]
- [[logs6:Make RL model work with small model]]
- [[logs7:Test RL with small model]]
- [[logs8:Understand policy entropy TO REVISIT]]