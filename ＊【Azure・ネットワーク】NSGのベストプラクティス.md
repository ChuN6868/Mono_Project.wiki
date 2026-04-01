# 概要

基本原則: 最小権限（必要な通信だけ許可、他は全拒否）

## 推奨される構成

### サブネットごとに NSG を1つ付ける

```
snet-fe-integration     ← NSG-FE
snet-be-integration     ← NSG-BE
snet-vm                 ← NSG-VM
snet-private-endpoints  ← NSG-PE
```

### 各 NSG のルール

NSG-FE（FE サブネット）

方向 | 許可する通信 | 理由
-- | -- | --
Out | → BE の PE (443) | API 呼び出し
Out | → App Config の PE (443) | Feature Flag 取得
Out | → App Insights (443) | テレメトリ送信

NSG-BE（BE サブネット）

方向 | 許可する通信 | 理由
-- | -- | --
Out | → PostgreSQL の PE (5432) | DB アクセス
Out | → App Config の PE (443) | Feature Flag 取得
Out | → App Insights (443) | テレメトリ送信

NSG-VM（VM サブネット）

方向 | 許可する通信 | 理由
-- | -- | --
In | Bastion → 22 | SSH 接続
Out | → PostgreSQL の PE (5432) | DB マイグレーション
Out | → AzureDevOps (443) | パイプライン通信

NSG-PE（Private Endpoint サブネット）

方向 | 許可する通信 | 理由
-- | -- | --
In | FE サブネット → 443 | FE→BE
In | BE サブネット → 5432 | BE→DB
In | BE サブネット → 443 | BE→AppConfig
In | VM サブネット → 5432 | VM→DB
In | FE サブネット → 443 | FE→AppConfig

全 NSG 共通: 上記以外は Deny（明示的に拒否ルールを追加）

## ベストプラクティスまとめ

原則 | 内容
-- | --
サブネット単位で付ける | NIC 単位ではなくサブネット単位が管理しやすい
明示的に Deny を書く | 既定の AllowVNet ルールを上書きしてサブネット間を制限
IP ではなくサービスタグを使う | AzureDevOps, AzureFrontDoor.Backend など
優先度に余裕を持たせる | 100, 200, 300... と間隔を空けて後からルール追加しやすくする
NSG Flow Logs を有効化 | 誰がどこに通信したかログを残す（トラブル調査に必須）
