### Understand Policy Gradient
#### 1: What specific output am I working on right now?
- What is policy gradient?
- We multiply loss value by reward, but what does it actually mean?
- How should we initialize model based on policy
- __Write blog about Policy Gradient__ [blog link](http://d.hatena.ne.jp/higepon/20180508)
##### TO READ in this order
1. __DONE__ [Deep Reinforcement Learning: Pong from Pixels](http://karpathy.github.io/2016/05/31/rl/)
   1. [Teaching](http://www0.cs.ucl.ac.uk/staff/d.silver/web/Teaching.html)
      1. __DONE__ [RL Course by David Silver - Lecture 1: Introduction to Reinforcement Learning - YouTube](https://www.youtube.com/watch?v=2pWv7GOvuf0) 
      `. __DONE Lecture 2:  Markov Decision Process
   1. [John Schulman 2: Deep Reinforcement Learning - YouTube](https://www.youtube.com/watch?v=oPGVsoBonLM)
1. __DONE__ [Policy gradients for reinforcement learning in TensorFlow (OpenAI gym CartPole environment)](https://gist.github.com/shanest/535acf4c62ee2a71da498281c2dfc4f4) __SHOULD REVISIT__
1. [Simple Reinforcement Learning with Tensorflow: Part 2 - Policy-based Agents](https://medium.com/@awjuliani/super-simple-reinforcement-learning-tutorial-part-2-ded33892c724)
1. https://github.com/williamFalcon/DeepRLHacks
1. http://joschu.net/docs/nuts-and-bolts.pdf
1. https://www.alexirpan.com/2018/02/14/rl-hard.html
1. https://blog.openai.com/deep-reinforcement-learning-from-human-preferences/

#### Questions to Answer
- should reward be positive and negative?
- should reward be normalized?
- we are summing up reward and multiply but it doesn't make sense?
  - each action(=each reply) should get reward?
- [Cross-entropy method - Wikipedia](https://en.wikipedia.org/wiki/Cross-entropy_method) Andrej said this is the first one we should do.
- Make matching charts
  - Pong case: batch, reward, policy
  - seq2seq case: batch, reward, policy

#### 2: Thinking out loud - e.g. hypotheses about the current problem, what to work on next, how can I verify


#### 3: A record of currently ongoing runs along with a short reminder of what question each run is supposed to answer
- run1: title

#### 4: Results of runs (TensorBoard graphs, any other significant observations), separated by type of run (e.g. by the environment the agent is being trained in)
