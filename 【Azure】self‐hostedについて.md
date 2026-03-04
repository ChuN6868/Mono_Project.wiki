 自社で用意・管理するビルド実行マシンのことです。

Azure DevOps Pipelinesには2種類のエージェントがあります：
  | Microsoft-hosted | Self-hosted
-- | -- | --
管理者 | Microsoft | 自分たち
マシン | Microsoftのクラウド上VM | 自社サーバーやVM
メンテナンス | 自動（毎回クリーンな環境） | 手動（ディスク管理等が必要）
コスト | 並列ジョブ数で課金 | マシン費用のみ