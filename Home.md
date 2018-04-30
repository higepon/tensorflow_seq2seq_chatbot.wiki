## Seq2Seq RL Chatbot implementation notes
### Links
- [[Algorithm for Reinforcement Learning]]

### Only show essential hparams
- Log 1: what specific output am I working on right now?
  - Currently we print all hparams, which includes eos_id which is not necessary.
  - We should remove them.
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - Make a white list of items
- Log 3: a record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
  - What to save. the hparams for comparison, and ipynb and related files.
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)



### See if RL works with medium model2


### ideas & concerns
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
- [[logs10:See if RL works with medium model]]