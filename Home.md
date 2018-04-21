## Seq2Seq RL Chatbot implementation notes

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
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)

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