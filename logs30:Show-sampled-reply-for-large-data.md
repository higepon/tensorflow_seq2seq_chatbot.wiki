## background
To start RL learning with sampled data, we should make sure samples coming from the learned model is good enough.
## steps
- __done__ Fix char garbage issue.
- __done__ Try some softmax_temperature values.
- __done__ disable clean data
- Save
- format
- save
- Show normal infer as well

softmax_temp=0.00001
- おはよ〜"((∩´︶`∩))"こんな早い時間に起きるなんて、わあ！なんという奇跡💩今日も1日だらだらだらだらしたいなあと
  -    [i] : おはあり！ は、お休みだよ！ は、お休みだから！ はないから！ は 
  -    [s]: おはあり！ は、お休みだよ！ は、お休みだから！ はないから！ は 

0.1
- おはよ〜"((∩´︶`∩))"こんな早い時間に起きるなんて、わあ！なんという奇跡💩今日も1日だらだらだらだらしたいなあと
  -     [i] : おはあり！ は、お休みだよ！ は、お休みだから！ はないから！ は 
  -   [s]: おはありです！ さんもお疲れ様です！ さんもお疲れ様です！ さんもお疲れ様 