## Seq2Seq RL Chatbot implementation notes

### See if RL framework is working 201804/15 (paused)
- Log 1: what specific output am I working on right now?
  - Before we go with complex RL, we should confirm if RL framework is working.
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - One of the easiest way is giving higher reward when reply length is longer.
  - by measuring average length by step, we should observe increase of average length.
  - steps
    - enable length reward
    - log average length
    - start RL
- Log 3: record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
  - if avg_len goes up eventually this is good sign.
  - reward also should go up
  - loss should converge
  - if avg_len don't go up, there's something wrong :(
  - Someone taught me reward should be averaged, because it has high variance.
  - __Paused here__, because we have to fix log issue to see the results.
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by environment the agent is being trained in)
  - TODO. This should be logged carefully.
  - TODO model/README + ipnyb
  - models20180414ReinforcementLearningLengthReward

### Consolidate logs
- Log 1: what specific output am I working on right now?
  - Current log system has some issues
    - Can't see whole log and too many log files generated
    - easy_tf_log and normal log co-exists
- Log 2: thinking out loud - e.g. hypotheses about the current problem, what to work on next
  - Read the document first
  - hostname might be the issue
  - try all the log files to see if there's actually the most recent one? or download?
- Log 3: record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
  - Reading [TensorBoard: Visualizing Learning  |  TensorFlow](https://www.tensorflow.org/programmers_guide/summaries_and_tensorboard)
  - Reading [tf.summary.FileWriter  |  TensorFlow](https://www.tensorflow.org/api_docs/python/tf/summary/FileWriter)
  - Reading[tensorflow/tensorboard: TensorFlow's Visualization Toolkit](https://github.com/tensorflow/tensorboard)
    - __important__ Why does it read the whole directory, rather than an individual file? You might have been using supervisor.py to run your model, in which case if TensorFlow crashes, the supervisor will restart it from a checkpoint. When it restarts, it will start writing to a new events file, and TensorBoard will stitch the various event files together to produce a consistent history of what happened.
  - [tensorflow/event_file_writer.py at r1.7 · tensorflow/tensorflow](https://github.com/tensorflow/tensorflow/blob/r1.7/tensorflow/python/summary/writer/event_file_writer.py)
    - filename naming rules is written in C++
      - [tensorflow/events_writer.cc at master · tensorflow/tensorflow](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/core/util/events_writer.cc)
````
  filename_ =
      strings::Printf("%s.out.tfevents.%010lld.%s%s", file_prefix_.c_str(),
                      static_cast<int64>(time_in_seconds),
                      port::Hostname().c_str(), file_suffix_.c_str());
````
  - We should check how tensorflow name the file-> See above.
  - Turns out tflog and normal log have different event log and they work fine together with tensorboard if they are in a same directory. See the graphs below.
    - <img src="wiki/images/rl_test/avg_reply_len.png" width="250"> <img src="wiki/images/rl_test/msec.png" width="250"><img src="wiki/images/rl_test/reward_average.png" width="250">
    - <img src="wiki/images/rl_test/reward.png" width="250"><img src="wiki/images/rl_test/root_validation_loss.png" width="250"><img src="wiki/images/rl_test/validation_loss.png" width="250">
  - Observations.
    - msec data looks wrong. We should check.
      - Actually it makes sense. The peaks are when saving model files.
      - It's going up because average len goes up (more computation when doing beam search)
    - avg_len goes up which maybe good
    - reward didn't go up much.
      - Okay I think loss and reward graph look very similar and which is not good at all.
      - I'm taking a look at reward implementation.
        - If I remember we should normalize reward. Let's do it.
        - let's divide by max_len.
    - would be great if we could match steps, somehow
- Log 4: results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by environment the agent is being trained in)


### ideas & concerns
- why data / secs has some peak?
- log the RL value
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