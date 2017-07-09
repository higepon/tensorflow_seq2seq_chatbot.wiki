## Basic flow
- Seq2SeqModel
  - [init](Seq2SeqModel) __DONE__ 
    - [model_with_buckets](model_with_buckets) __DONE__
      - [embedding_attention_seq2seq](embedding_attention_seq2seq) __DONE__
        - [embedding_attention_decoder](embedding_attention_decoder) __DONE__
          - [attention_decoder](attention_decoder)
  - step __Later__

## Basic flow with beam_search enabled
- Seq2SeqModel
  - [init](Seq2SeqModel) 
    - [model_with_buckets](model_with_buckets)
      - [embedding_attention_seq2seq](embedding_attention_seq2seq)
        - [embedding_attention_decoder](embedding_attention_decoder) __different loop_function__
          - [beam_attention_decoder](beam_attention_decoder) __this is different__
            - [loop_function](loop_function)
  - step __Later__