## Seq2Seq RL Chatbot implementation notes

#### Make RL model work with small model 2018/04/18
- Log 1: what specific output am I working on right now?
  - Make it possible RL model run with small models, so that we can save time.
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - first we should extract parameters for the training loop, so that we can run it with hparams
  - make it run with mode == Test
- Log 3: record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
  - should commit the change first
  - Should have graphs here and think about next steps.
  -  <img src="wiki/images/rl_test_small/reward_avarage.png" width="250">
  -  <img src="wiki/images/rl_test_small/avg_reply_len.png" width="250">
  -  <img src="wiki/images/rl_test_small/validation_loss.png" width="250">
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by environment the agent is being trained in)

#### Test RL with small model




### ideas & concerns
- log policy entropy
- limit iteration to see if the learning works.

### log template

- Log 1: what specific output am I working on right now?
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
- Log 3: record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by environment the agent is being trained in)


## History
- [[logs0:old]]
- [[logs1:Use easy tf log]]
- [[logs2:Revisit auth on PyDrive]]
- [[logs3:How to save model]]
- [[logs4:See if RL framework is working]]
- [[logs5:Consolidate logs]]