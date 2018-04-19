## Seq2Seq RL Chatbot implementation notes



#### Test RL with small model 2018/04/19
- Log 1: what specific output am I working on right now?
  - I try to verify the RL framework is working.
  - If avg_len goes up and it's reproducable, it's working
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - Run and observe graph
  - <img src="wiki/images/rl_test_small/validation_loss.png" width="250">
  - The loss begin with 20, oops forgot to copy the learned model.
  - Here are the results from small data RL initialized from normal seq2seq.
    - <img src="wiki/images/rl_test_small2/validation_loss.png" width="250"><img src="wiki/images/rl_test_small2/avg_reply_len.png" width="250"><img src="wiki/images/rl_test_small2/reward_average.png" width="250">
  - Observations
    - valid_loss seems okay, it started from almost zero and goes down.
    - reward and reply_len don't change
      - for each input, model is returning exact same reward.
  - Things to do
    - Check if we can reproduce.
    - And think.
- Log 3: record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by environment the agent is being trained in)


### ideas & concerns
- msec / data is still wrong. we should fix.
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
- [[logs6:Make RL model work with small model]]