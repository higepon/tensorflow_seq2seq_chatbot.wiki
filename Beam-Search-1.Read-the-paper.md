## Read [Sequence to Sequence Learning with Neural Networks](http://papers.nips.cc/paper/5346-sequence-to-sequence-learning-with-neural-networks.pdf)
- Basic idea variable length seq -> LSTM1 (encoder) -> fixed vector -> LSTM2 (decoder) -> variable seq (the output)
- An RNN cell can learn probability distribution
`[0.1, 0.0002, 0.3]`
- An RNN can learn a probability distribution over a sequence by being trained to predict the next symbol in a sequence. `p(xt| xt−1, . . . , x1).`
