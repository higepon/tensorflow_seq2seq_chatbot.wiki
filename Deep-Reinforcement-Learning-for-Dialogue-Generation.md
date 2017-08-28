ルール：ごまかさない。日本語でOK。適宜手書きの数式など入れること。
### 参考リンク
* [参考実装](https://github.com/liuyuemaicha/Deep-Reinforcement-Learning-for-Dialogue-Generation-in-tensorflow)

## Abstract
seq2seq は良いのだけど未来の会話の方向性を無視した近視眼的な output を出しがち。future reward をモデル化することで良いゴールを達成するよ。提案するモデルでは2人の virtual agent をシミュレートする。vitual agents は policy gradient mothods を使って良い sequence がでるように reward を与えられる。

## Intorduciton
Seq2Seq は1つ前の発話から、次に最も起きそうな発話を generate する。Seq2Seq はすごく良いけど2つの問題点がある。

(1) maximum-likelihood estimation (MLE) objective function 使っているけど。これが人間相手の会話で一番良い方法かわからないよね。人間と会話することを教えるのにこれ最善なのだろうか。面白くて、多様で、情報に富んだフィードバックを提供しつつユーザーを keep engaged できるかな。
具体的な例としては seq2seq はすごく generic な返事をしがち。I don't know とか。（筆者注：これは僕の chatbot でも起こっていて問題視している）

(2) 無限ループに入るパターンがあること。
例）

```
A: Where are you going? 
B: I’m going to the restroom.
A: See you later.
B: See you later.
A: See you later.
B: See you later.
```

これも MLE が繰り返しを認識していないことが原因である。

というわけなので以下の2点の改善ができそう。

(X) chatbot の真の目的を reward として定義できる (MLE ではなく）

(Y) generic response が long term でどういう影響をあたえるのかモデリングする

Neural reinforcement learning (RL) というものを導入する。これにより developer が long term rewards を設定できる。これらを実現するために seq2seq を backbone として、2人の virtual agent が可能性のある返信を模索しつつ予想される reward を最大化するように動作する。
我々の良い会話の定義は
- 将来を考慮している（forward-looking)
- 会話のキャッチボールが続く(interactive)
- 首尾一貫としている（coherent)

でこれらをヒューリスティックにおおよそ定義する。
ちなみに MLE は最尤推定な。

## Related Work
略
