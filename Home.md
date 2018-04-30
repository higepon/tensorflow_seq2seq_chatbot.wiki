## Seq2Seq RL Chatbot implementation notes
### Links
- [[Algorithm for Reinforcement Learning]]

### See if RL works with medium model2
#### 1: What specific output am I working on right now?
- Run RL multiple times and see if it's stable.
#### 2: Thinking out loud - e.g. hypotheses about the current problem, what to work on next, how can I verify
- We saw great results in the past. We may need some luck to get it.
- Let's run 10 and see if we'd see it again.
- Note that we increase num_steps for base seq2seq, so that we know it converged.

#### 3: A record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
- run1:Trial 1
  - Put answer here once it's done
- run2: xxx
- What to save. the hparams for comparison, and ipynb and related files.
#### 4: Results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)
##### run1
- >hparams
- mega.nz directory
- graphs as table





## Log Template
### 1: What specific output am I working on right now?
- 
### 2: Thinking out loud - e.g. hypotheses about the current problem, what to work on next, how can I verify

### 3: A record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
- run1: xxx
  - Put answer here once it's done
- run2: xxx

- What to save. the hparams for comparison, and ipynb and related files.
### 4: Results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)
#### run1
- >hparams
- mega.nz directory
- graphs



### ideas & concerns
- log policy entropy
- limit iteration to see if the learning works.
- save iterator state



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