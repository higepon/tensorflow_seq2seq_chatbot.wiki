## Read [Sequence to Sequence Learning with Neural Networks](http://papers.nips.cc/paper/5346-sequence-to-sequence-learning-with-neural-networks.pdf)
- Basic idea variable length seq -> LSTM1 (encoder) -> fixed vector -> LSTM2 (decoder) -> variable seq (the output)

### 3.2 Decoding and Rescoring
- Save log probability of every hypothesis with our LSTM
- Use small B candidates and DFS and compute log probability