## Seq2Seq RL Chatbot implementation notes

### Understand policy entropy 2018/04/21
- Log 1: what specific output am I working on right now?
  - Understand policy entropy
  - Actionable steps for log and implement policy entropy
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - Read [Lessons Learned Reproducing a Deep Reinforcement Learning Paper](http://amid.fish/reproducing-deep-rl)
  - Read [williamFalcon/DeepRLHacks: Hacks for training RL systems from John Schulman's lecture at Deep RL Bootcamp (Aug 2017)](https://github.com/williamFalcon/DeepRLHacks)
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
- [[logs7:Test RL with small model]]