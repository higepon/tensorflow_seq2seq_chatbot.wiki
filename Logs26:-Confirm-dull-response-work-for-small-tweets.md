| Log Type | Detail |
| ---- | ---- |
| 1: What specific output am I working on right now? | Confirming if dull responses RL works as expected. |
| 2: Thinking out loud  <br>- hypotheses about the current problem<br>- what to work on next<br>- how can I verify | Run the set up 4 times. And observe. |
| 3: A record of currently ongoing runs along with a short reminder of what question each run is supposed to answer | - Does the improved reply have less dull responses?<br> - Did reward go up eventually? |
| 4: Results of runs and conclusion| it worked as expected, but normal good replies are also affected. Should implement Mutual information first. |
| 5: Next steps| Implement Mutual information. |
| 6: mega.nz |  |

### Run 1
- 20180606083224_rl_test
- Reward eventually went up.
- dull responses (__and good responses__) disappeard!
Final result example.
> おはようございます。寒いですね。->ーー[EOS][EOS]

### Run 2
- 20180606083944_rl_test
- Reward eventually went up.
- dull responses (__and good responses__) disappeard!
Final result example.
> 今回もよろしくです。[PAD][PAD][PAD]->ーーーーーーーー

| <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test20180618/reward1.png" width="250">      | <img src="https://github.com/higepon/tensorflow_seq2seq_chatbot/wiki/images/rl_test20180618/reward2.png" width="250"> |
