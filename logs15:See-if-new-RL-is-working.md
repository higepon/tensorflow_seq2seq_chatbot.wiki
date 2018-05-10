### See if new RL is working
#### 1: What specific output am I working on right now?
- In [[logs14:Normalize Reward]], we fixed reward logic. We want to confirm if it's working.

#### 2: Thinking out loud - e.g. hypotheses about the current problem, what to work on next, how can I verify
Repeat some of the trials we did in [[logs11:See if RL works with medium model2]], and see if we have some changes in avg_reply_len.

#### 3: A record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
- run1: title

#### 4: Results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)
##### run1
- hparams >
- mega.nz directory: 20180430rl_test_medium7

| seq2seq        |           |     |
| ------------- |:-------------:| -----:|
| <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium7/a.png" width="250">      | <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium7/b.png" width="250"> | <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium7/c.png" width="250"> |

| RL        |           |     |
| ------------- |:-------------:| -----:|
| <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium7/x.png" width="250">      | <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium7/y.png" width="250"> | <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test_medium7/z.png" width="250"> |

