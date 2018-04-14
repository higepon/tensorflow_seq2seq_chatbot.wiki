## Seq2Seq RL Chatbot implementation notes

### Use easy-tf-log 2018/4/14
- [mrahtz/easy-tf-log: Easy TensorFlow logging for quick prototypes](https://github.com/mrahtz/easy-tf-log) introduced in [Lessons Learned Reproducing a Deep Reinforcement Learning Paper](http://amid.fish/reproducing-deep-rl).
- Log 1: what specific output am I working on right now?
  - Hopefully replace complex log of val_loss, loss and reward by this.
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - install
  - import
  - log
  - upload to drive
  - see it in tensorboard
  - commit
- Log 3: record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
  - N/A
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by environment the agent is being trained in)

Install
````
pip install git+https://github.com/mrahtz/easy-tf-log#egg=easy-tf-log[tf_gpu]
````