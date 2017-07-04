## Error
`ValueError: Shape must be rank 2 but is rank 1 for 'model_with_buckets/sequence_loss/sequence_loss_by_example/sampled_softmax_loss/MatMul_1' (op: 'MatMul') with input shapes: [?], [?,256].`

comes from

`File "/Users/higepon/Dropbox/tensorflow_seq2seq_chatbot/lib/seq2seq_model.py", line 120, in sampled_loss
    num_classes=self.target_vocab_size),`
which is

`        return tf.cast(`
            `tf.nn.sampled_softmax_loss(`
                `weights=local_w_t,`
                `biases=local_b,`
                `labels=labels,`
                `inputs=local_inputs,`
                `num_sampled=num_samples,`
                `num_classes=self.target_vocab_size),`
            `dtype)`