Now I know how LSTM works. I should be able to answer where to implement beam search in the seq2seq.py.

I guess
- The LSTM is trained
  - Input L length fixed vector
  - Output variable length vector
  - Prediction is list of [0.1(apple), 0.0001(poop), 0.3(orange)]