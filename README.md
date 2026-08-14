# BipedalWalkerHardcore-v3_continual_learning_pipeline
大学チームプロジェクト用に、Google Colab無料枠で再現できる形へ整理した学習・評価ノートブックです。
- 目的: 二足歩行エージェントの安定歩行と障害物突破
- アルゴリズム: Truncated Quantile Critics (TQC)
- 工夫: 報酬整形ラッパー、観測インデックスの検証、Google Driveへのチェックポイント／リプレイバッファ保存、継続学習、評価曲線の分析
- 注意: V字型の評価曲線はQ値過大評価を含む学習不安定性の兆候として扱い、因果を断定しません。
