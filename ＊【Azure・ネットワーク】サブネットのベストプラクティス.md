# サブネット設計 ベストプラクティス

## 基本原則

- **役割ごとにサブネットを分割する**（同じ NSG ルールを適用したいものを同じサブネットにまとめる）
- **最小権限の原則**: 必要な通信だけ許可し、それ以外は全て拒否する
- **サイズは余裕を持たせる**: 後からの変更は困難なため、最初から余裕を確保する

---

## サブネット構成

### VNet アドレス空間

| 項目 | 値 |
|------|-----|
| VNet 名 | vnet-{プロジェクト名}-{env} |
| アドレス空間 | 10.0.0.0/16 (65,536 IP) |

### サブネット一覧

| サブネット名 | CIDR | IP数 | 用途 | NSG |
|-------------|------|------|------|-----|
| snet-fe-integration | 10.0.1.0/26 | 64 | FE WebApp の VNet 統合（送信用） | NSG-FE |
| snet-be-integration | 10.0.2.0/26 | 64 | BE WebApp の VNet 統合（送信用） | NSG-BE |
| snet-vm | 10.0.3.0/27 | 32 | DevOps Self-hosted Agent (VM) | NSG-VM |
| snet-private-endpoints | 10.0.4.0/24 | 256 | 全 Private Endpoint を集約 | NSG-PE |
| snet-bastion | 10.0.5.0/26 | 64 | Azure Bastion（使用する場合） | NSG-Bastion |

### サイズの選定理由

| サブネット | サイズ | 理由 |
|-----------|--------|------|
| VNet 統合用 (FE/BE) | /26 (64 IP) | App Service のインスタンス数分の IP が必要。Microsoft 推奨の最低サイズ |
| VM 用 | /27 (32 IP) | DevOps Agent 数台であれば十分 |
| Private Endpoint 用 | /24 (256 IP) | PE 1つにつき 1 IP を消費。将来の PE 追加に備えて余裕を確保 |
| Bastion 用 | /26 (64 IP) | Azure Bastion の最小要件が /26 |

---

## サブネットの分割理由

### FE と BE を分ける理由

FE は DB にアクセス不可、BE は DB にアクセス可能という異なる通信ルールを適用する必要がある。
同じサブネットに入れると NSG で個別制御ができない。

### Private Endpoint を1つのサブネットにまとめる理由

- PE ごとにサブネットを分けると管理が煩雑になる
- NSG 1つで全 PE への受信元を制御できる
- PE が増えてもサブネット追加が不要

### VNet 統合サブネットと PE サブネットを分ける理由

Azure の制約として、VNet 統合に使用するサブネットに Private Endpoint を配置できない。

---

## NSG ルール設計

### NSG-FE（FE サブネット）

| 優先度 | 方向 | 送信元 | 宛先 | ポート | アクション | 説明 |
|--------|------|--------|------|--------|-----------|------|
| 100 | Outbound | snet-fe-integration | snet-private-endpoints | 443 | Allow | FE → BE (Private Endpoint) |
| 110 | Outbound | snet-fe-integration | snet-private-endpoints | 443 | Allow | FE → App Configuration |
| 120 | Outbound | snet-fe-integration | AzureMonitor | 443 | Allow | テレメトリ送信 |
| 200 | Outbound | * | * | * | Deny | その他全て拒否 |

### NSG-BE（BE サブネット）

| 優先度 | 方向 | 送信元 | 宛先 | ポート | アクション | 説明 |
|--------|------|--------|------|--------|-----------|------|
| 100 | Outbound | snet-be-integration | snet-private-endpoints | 5432 | Allow | BE → PostgreSQL |
| 110 | Outbound | snet-be-integration | snet-private-endpoints | 443 | Allow | BE → App Configuration |
| 120 | Outbound | snet-be-integration | AzureMonitor | 443 | Allow | テレメトリ送信 |
| 200 | Outbound | * | * | * | Deny | その他全て拒否 |

### NSG-VM（VM サブネット）

| 優先度 | 方向 | 送信元 | 宛先 | ポート | アクション | 説明 |
|--------|------|--------|------|--------|-----------|------|
| 100 | Inbound | AzureBastionSubnet | snet-vm | 22 | Allow | Bastion → SSH |
| 200 | Inbound | * | * | * | Deny | その他受信全拒否 |
| 100 | Outbound | snet-vm | snet-private-endpoints | 5432 | Allow | VM → PostgreSQL |
| 110 | Outbound | snet-vm | AzureDevOps | 443 | Allow | パイプライン通信 |
| 200 | Outbound | * | * | * | Deny | その他送信全拒否 |

### NSG-PE（Private Endpoint サブネット）

| 優先度 | 方向 | 送信元 | 宛先 | ポート | アクション | 説明 |
|--------|------|--------|------|--------|-----------|------|
| 100 | Inbound | snet-fe-integration | snet-private-endpoints | 443 | Allow | FE → BE / AppConfig |
| 110 | Inbound | snet-be-integration | snet-private-endpoints | 5432 | Allow | BE → PostgreSQL |
| 120 | Inbound | snet-be-integration | snet-private-endpoints | 443 | Allow | BE → App Configuration |
| 130 | Inbound | snet-vm | snet-private-endpoints | 5432 | Allow | VM → PostgreSQL |
| 200 | Inbound | * | * | * | Deny | その他受信全拒否 |

---

## NSG 運用のベストプラクティス

| 原則 | 内容 |
|------|------|
| サブネット単位で付ける | NIC 単位ではなくサブネット単位が管理しやすい |
| 明示的に Deny を書く | 既定の AllowVNet ルール (65000) を上書きしてサブネット間を制限する |
| IP ではなくサービスタグを使う | `AzureDevOps`, `AzureMonitor` 等。IP 変更時も自動追従される |
| 優先度に余裕を持たせる | 100, 110, 120... と間隔を空けて後からルール追加しやすくする |
| NSG Flow Logs を有効化 | 通信ログを Log Analytics に送信し、トラブル調査に備える |

---

## アンチパターン（避けるべき設計）

| NG パターン | 理由 |
|------------|------|
| 全リソースを 1 つのサブネットに入れる | NSG で細かいアクセス制御ができない |
| リソース 1 個ずつサブネットを作る | 管理が煩雑になり IP アドレスも無駄になる |
| サブネットサイズをギリギリにする | スケールアウト時に IP が不足する |
| FE と BE を同じサブネットにする | DB へのアクセス制御を分離できない |
| NSG ルールを追加せず既定ルールのまま運用 | VNet 内が全通信許可のままになる |
