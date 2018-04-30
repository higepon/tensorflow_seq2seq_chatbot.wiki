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
    - RL case __I think this is somehow wrong, because avg_len is > 30 __
      - > [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'master'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '1pHnOuT_7JjD1TS8VQ4KN9oUiblBIABXJ'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 2), ('num_train_steps', 6240), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
      - <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium2/a.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium2/b.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium2/c.png" width="250">
  - compare above with normal training.
    - normal training
    - > [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'master'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '1pHnOuT_7JjD1TS8VQ4KN9oUiblBIABXJ'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 2), ('num_train_steps', 6240), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
    - <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium3/a.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium3/b.png" width="250">
    - This looks great, we should confirm this with the latest refactoring version.
      - The refactoring made tesorboard graphs noisey. Let's fix it.
      - > normal for initial: [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'slave'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '161ler0gTpsvFUPAvc4x1__jyClJ_8IyB'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 2), ('num_train_steps', 6240), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
      - > rl: dst_hparams: [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'slave'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '161ler0gTpsvFUPAvc4x1__jyClJ_8IyB'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 2), ('num_train_steps', 6240), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
      - <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium4/a.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium4/b.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium4/c.png" width="250">
    - I think we lost some parameters, so adding it.
    - Experimen link [Before test. · higepon/tensorflow_seq2seq_chatbot@72c56b4](https://github.com/higepon/tensorflow_seq2seq_chatbot/commit/72c56b49c237db052d2dbc7918ccc570c278f748)
      - > ===== Train RL tweets_medium.txt ====
src: [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.5), ('learning_rate_decay', 0.99), ('machine', 'master'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '18lYBgKvX3AG1zhwJqP1tRYJU688U1N95'), ('model_path', 'model/tweet_large'), ('num_layers', 2), ('num_train_steps', 1560), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
dst: [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'master'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '1pHnOuT_7JjD1TS8VQ4KN9oUiblBIABXJ'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 2), ('num_train_steps', 3120), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
     - <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium5/a.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium5/b.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium5/c.png" width="250">
     - saved in 20180430ReinforcementLearningMedium in mega.nz
     - > ===== Train RL tweets_medium.txt ====
src: [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.5), ('learning_rate_decay', 0.99), ('machine', 'slave'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '1KdMwLNbUfI_PZ5QTyi2zvcS___ct399p'), ('model_path', 'model/tweet_large'), ('num_layers', 2), ('num_train_steps', 1560), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
dst: [('batch_size', 64), ('beam_width', 0), ('debug_verbose', False), ('decoder_length', 30), ('embedding_size', 256), ('encoder_length', 30), ('eos_id', 1), ('eos_token', '[EOS]'), ('learning_rate', 0.1), ('learning_rate_decay', 0.99), ('machine', 'slave'), ('max_gradient_norm', 5.0), ('model_folder_in_drive', '161ler0gTpsvFUPAvc4x1__jyClJ_8IyB'), ('model_path', 'model/tweet_large_rl'), ('num_layers', 2), ('num_train_steps', 3120), ('num_units', 512), ('pad_id', 2), ('pad_token', '[PAD]'), ('sos_id', 0), ('sos_token', '[SOS]'), ('unk_id', 3), ('unk_token', '[UNK]'), ('use_attention', True), ('vocab_size', 5000)]
     - <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium6/a.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium6/b.png" width="250"><img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium6/c.png" width="250">



### ideas & concerns
- plot is not working
- plot reward should be good.
- log policy entropy
- limit iteration to see if the learning works.
- save iterator state

### log template
- Log 1: what specific output am I working on right now?
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
- Log 3: a record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
  - What to save. the hparams for comparison, and ipynb and related files.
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
- [[logs9:Fix msec data issue]]