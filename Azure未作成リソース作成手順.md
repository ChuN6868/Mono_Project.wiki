# Azure Portal リソース作成手順書

本ドキュメントでは、Bicep で未作成のリソースを Azure Portal 上で作成する手順を記載する。
既存リソースとの依存関係を考慮し、推奨する作成順に並べている。

---

## 命名規則

既存の Bicep リソースに合わせ、以下の命名規則を使用する。

```
{リソース種別}-{プロジェクト名}-{環境}-{用途}

例:
  vnet-bicep-dev
  nsg-bicep-dev-fe
  pe-bicep-dev-postgresql
  kv-bicep-dev
```

---

## 既存リソース（Bicep 作成済み）

| リソース | 名前 |
|---------|------|
| App Service Plan | plan-bicep-lesson-dev-hogehoge |
| WebApp (FE Google Auth) | app-bicep-lesson-dev-fe-google-20260314 |
| WebApp (FE Entra ID Auth) | app-bicep-lesson-dev-fe-entraid-20260314 |
| WebApp (BE Spring Boot) | app-bicep-lesson-dev-be-hogehoge-20260314 |
| Log Analytics | logAna-bicep-dev |
| Application Insights | applicationInsights-bicep-dev |

---

## 作成順序の全体像

```
Step 1: Key Vault
Step 2: VNet + サブネット
Step 3: NSG（5つ）→ サブネットに関連付け
Step 4: Private DNS Zone（4つ）
Step 5: Private Endpoint（4つ）
Step 6: WebApp の VNet 統合
Step 7: PostgreSQL Flexible Server
Step 8: App Configuration
Step 9: VM（DevOps Self-hosted Agent）+ NIC
Step 10: Front Door + WAF Policy
Step 11: Azure Bastion（任意）
Step 12: Azure Monitor アラート設定
```

---

## Step 1: Key Vault

シークレット管理の基盤。他のリソースより先に作成し、シークレットを集約する。

### 前提条件

- なし（最初に作成する）

### 作成手順

1. Azure Portal →「リソースの作成」→「Key Vault」を検索 → 作成
2. 基本タブ
   - リソースグループ: 既存のリソースグループを選択
   - Key Vault 名: `kv-bicep-dev`
   - リージョン: Japan East
   - 価格レベル: Standard
3. アクセス構成タブ
   - アクセス許可モデル: **Azure ロールベースのアクセス制御 (RBAC)**
4. ネットワークタブ
   - ここでは「すべてのネットワーク」のまま（後で Private Endpoint 作成後に変更）
5. 確認および作成 → 作成

### 作成後の作業

- 既存の WebApp の App Settings にある `GOOGLE_CLIENT_SECRET`, `ENTRA_ID_CLIENT_SECRET` を Key Vault のシークレットに移行する
- WebApp の System-assigned Managed Identity を有効化し、Key Vault の「Key Vault Secrets User」ロールを付与する

---

## Step 2: VNet + サブネット

ネットワークの土台。全てのネットワーク系リソースはこの上に構築する。

### 前提条件

- なし

### 作成手順

1. Azure Portal →「リソースの作成」→「仮想ネットワーク」を検索 → 作成
2. 基本タブ
   - リソースグループ: 既存のリソースグループを選択
   - 名前: `vnet-bicep-dev`
   - リージョン: Japan East
3. IP アドレスタブ
   - アドレス空間: `10.0.0.0/16`
   - 以下のサブネットを追加:

| サブネット名 | アドレス範囲 | 用途 |
|-------------|-------------|------|
| snet-fe-integration | 10.0.1.0/26 | FE WebApp VNet 統合 |
| snet-be-integration | 10.0.2.0/26 | BE WebApp VNet 統合 |
| snet-vm | 10.0.3.0/27 | DevOps Agent VM |
| snet-private-endpoints | 10.0.4.0/24 | 全 Private Endpoint 集約 |
| AzureBastionSubnet | 10.0.5.0/26 | Azure Bastion（名前は固定） |

4. 確認および作成 → 作成

### 注意事項

- `AzureBastionSubnet` は Azure が要求する固定名。変更不可
- `default` サブネットが自動作成される場合は削除してよい

---

## Step 3: NSG（5つ）→ サブネットに関連付け

各サブネットのファイアウォールルール。

### 前提条件

- Step 2: VNet + サブネット

### 3-1. NSG の作成（5つ分繰り返す）

1. Azure Portal →「リソースの作成」→「ネットワーク セキュリティ グループ」を検索 → 作成
2. 基本タブ
   - 名前: 下表を参照
   - リージョン: Japan East
3. 確認および作成 → 作成

| NSG 名 | 関連付けるサブネット |
|--------|-------------------|
| nsg-bicep-dev-fe | snet-fe-integration |
| nsg-bicep-dev-be | snet-be-integration |
| nsg-bicep-dev-vm | snet-vm |
| nsg-bicep-dev-pe | snet-private-endpoints |
| nsg-bicep-dev-bastion | AzureBastionSubnet |

### 3-2. NSG をサブネットに関連付け

1. 作成した NSG を開く → 左メニュー「サブネット」→「関連付け」
2. 仮想ネットワーク: `vnet-bicep-dev`
3. サブネット: 上表の対応するサブネットを選択
4. OK

### 3-3. NSG ルールの追加

各 NSG を開き、左メニュー「受信セキュリティ規則」「送信セキュリティ規則」からルールを追加する。

#### nsg-bicep-dev-fe（FE サブネット）

| 方向 | 優先度 | 名前 | 送信元 | 宛先 | ポート | アクション |
|------|--------|------|--------|------|--------|-----------|
| 送信 | 100 | Allow-FE-to-PE-443 | 10.0.1.0/26 | 10.0.4.0/24 | 443 | 許可 |
| 送信 | 110 | Allow-FE-to-AzureMonitor | 10.0.1.0/26 | AzureMonitor | 443 | 許可 |
| 送信 | 200 | Deny-All-Outbound | * | * | * | 拒否 |

#### nsg-bicep-dev-be（BE サブネット）

| 方向 | 優先度 | 名前 | 送信元 | 宛先 | ポート | アクション |
|------|--------|------|--------|------|--------|-----------|
| 送信 | 100 | Allow-BE-to-PE-5432 | 10.0.2.0/26 | 10.0.4.0/24 | 5432 | 許可 |
| 送信 | 110 | Allow-BE-to-PE-443 | 10.0.2.0/26 | 10.0.4.0/24 | 443 | 許可 |
| 送信 | 120 | Allow-BE-to-AzureMonitor | 10.0.2.0/26 | AzureMonitor | 443 | 許可 |
| 送信 | 200 | Deny-All-Outbound | * | * | * | 拒否 |

#### nsg-bicep-dev-vm（VM サブネット）

| 方向 | 優先度 | 名前 | 送信元 | 宛先 | ポート | アクション |
|------|--------|------|--------|------|--------|-----------|
| 受信 | 100 | Allow-Bastion-SSH | 10.0.5.0/26 | 10.0.3.0/27 | 22 | 許可 |
| 受信 | 200 | Deny-All-Inbound | * | * | * | 拒否 |
| 送信 | 100 | Allow-VM-to-PE-5432 | 10.0.3.0/27 | 10.0.4.0/24 | 5432 | 許可 |
| 送信 | 110 | Allow-VM-to-DevOps | 10.0.3.0/27 | AzureDevOps | 443 | 許可 |
| 送信 | 200 | Deny-All-Outbound | * | * | * | 拒否 |

#### nsg-bicep-dev-pe（Private Endpoint サブネット）

| 方向 | 優先度 | 名前 | 送信元 | 宛先 | ポート | アクション |
|------|--------|------|--------|------|--------|-----------|
| 受信 | 100 | Allow-FE-to-PE-443 | 10.0.1.0/26 | 10.0.4.0/24 | 443 | 許可 |
| 受信 | 110 | Allow-BE-to-PE-5432 | 10.0.2.0/26 | 10.0.4.0/24 | 5432 | 許可 |
| 受信 | 120 | Allow-BE-to-PE-443 | 10.0.2.0/26 | 10.0.4.0/24 | 443 | 許可 |
| 受信 | 130 | Allow-VM-to-PE-5432 | 10.0.3.0/27 | 10.0.4.0/24 | 5432 | 許可 |
| 受信 | 200 | Deny-All-Inbound | * | * | * | 拒否 |

#### nsg-bicep-dev-bastion（Bastion サブネット）

| 方向 | 優先度 | 名前 | 送信元 | 宛先 | ポート | アクション |
|------|--------|------|--------|------|--------|-----------|
| 受信 | 100 | Allow-Internet-HTTPS | Internet | * | 443 | 許可 |
| 受信 | 110 | Allow-GatewayManager | GatewayManager | * | 443 | 許可 |
| 受信 | 120 | Allow-AzureLoadBalancer | AzureLoadBalancer | * | 443 | 許可 |
| 受信 | 130 | Allow-BastionHostComm | VirtualNetwork | * | 8080, 5701 | 許可 |
| 受信 | 200 | Deny-All-Inbound | * | * | * | 拒否 |
| 送信 | 100 | Allow-SSH-to-VNet | * | VirtualNetwork | 22 | 許可 |
| 送信 | 110 | Allow-RDP-to-VNet | * | VirtualNetwork | 3389 | 許可 |
| 送信 | 120 | Allow-AzureCloud | * | AzureCloud | 443 | 許可 |
| 送信 | 130 | Allow-BastionComm | * | VirtualNetwork | 8080, 5701 | 許可 |
| 送信 | 200 | Deny-All-Outbound | * | * | * | 拒否 |

---

## Step 4: Private DNS Zone（4つ）

Private Endpoint で名前解決するために必要。

### 前提条件

- Step 2: VNet

### 4-1. Private DNS Zone の作成（4つ分繰り返す）

1. Azure Portal →「リソースの作成」→「プライベート DNS ゾーン」を検索 → 作成
2. 基本タブ
   - リソースグループ: 既存のリソースグループを選択
   - 名前: 下表を参照

| DNS Zone 名 | 対象リソース |
|-------------|-------------|
| privatelink.azurewebsites.net | WebApp (FE / BE) |
| privatelink.postgres.database.azure.com | PostgreSQL |
| privatelink.azconfig.io | App Configuration |
| privatelink.vaultcore.azure.net | Key Vault |

3. 確認および作成 → 作成

### 4-2. VNet リンクの作成

各 Private DNS Zone に対して VNet をリンクする。

1. 作成した Private DNS Zone を開く → 左メニュー「仮想ネットワーク リンク」→ 追加
2. リンク名: `link-vnet-bicep-dev`
3. 仮想ネットワーク: `vnet-bicep-dev`
4. 自動登録を有効にする: いいえ
5. OK

---

## Step 5: Private Endpoint（4つ）

PaaS リソースへのプライベート接続を確立する。

### 前提条件

- Step 2: VNet + サブネット（snet-private-endpoints）
- Step 4: Private DNS Zone
- 接続先リソースが作成済みであること

### 注意

PostgreSQL と App Configuration はまだ作成していないため、ここではまず **既存の WebApp (FE)、WebApp (BE)、Key Vault** の Private Endpoint を作成する。
PostgreSQL と App Configuration の Private Endpoint は、それぞれのリソース作成時（Step 7, 8）に一緒に作成する。

### 5-1. WebApp (FE) の Private Endpoint

1. Azure Portal → 対象の WebApp (FE) を開く → 左メニュー「ネットワーク」
2. 「プライベート エンドポイント」→「追加」
3. 基本タブ
   - 名前: `pe-bicep-dev-fe-entraid`
   - リージョン: Japan East
4. リソースタブ
   - 対象サブリソース: sites
5. 仮想ネットワークタブ
   - 仮想ネットワーク: `vnet-bicep-dev`
   - サブネット: `snet-private-endpoints`
6. DNS タブ
   - プライベート DNS ゾーンとの統合: はい
   - DNS ゾーン: `privatelink.azurewebsites.net`
7. 確認および作成 → 作成

### 5-2. WebApp (BE) の Private Endpoint

上記と同様の手順で作成する。

- 名前: `pe-bicep-dev-be`
- 対象: BE WebApp
- その他設定は同一

### 5-3. Key Vault の Private Endpoint

1. Azure Portal → Key Vault `kv-bicep-dev` を開く → 左メニュー「ネットワーク」
2. 「プライベート エンドポイント接続」タブ →「追加」
3. 基本タブ
   - 名前: `pe-bicep-dev-keyvault`
   - リージョン: Japan East
4. リソースタブ
   - 対象サブリソース: vault
5. 仮想ネットワークタブ
   - 仮想ネットワーク: `vnet-bicep-dev`
   - サブネット: `snet-private-endpoints`
6. DNS タブ
   - プライベート DNS ゾーンとの統合: はい
   - DNS ゾーン: `privatelink.vaultcore.azure.net`
7. 確認および作成 → 作成

### 5-4. パブリックアクセスの無効化

Private Endpoint 作成後、各リソースのパブリックアクセスを無効化する。

- **WebApp (FE / BE)**: 左メニュー「ネットワーク」→ パブリックアクセス →「無効」に変更
- **Key Vault**: 左メニュー「ネットワーク」→ ファイアウォールと仮想ネットワーク →「プライベート エンドポイントからのアクセスのみ許可」

---

## Step 6: WebApp の VNet 統合

WebApp からの送信トラフィックを VNet 経由にする。

### 前提条件

- Step 2: VNet + サブネット（snet-fe-integration, snet-be-integration）
- 既存の WebApp (FE, BE)

### 6-1. FE WebApp の VNet 統合

1. Azure Portal → FE WebApp を開く → 左メニュー「ネットワーク」
2. 「送信トラフィック」セクション →「VNet 統合」→「VNet 統合の追加」
3. 設定
   - 仮想ネットワーク: `vnet-bicep-dev`
   - サブネット: `snet-fe-integration`
4. OK

### 6-2. BE WebApp の VNet 統合

1. Azure Portal → BE WebApp を開く → 左メニュー「ネットワーク」
2. 「送信トラフィック」セクション →「VNet 統合」→「VNet 統合の追加」
3. 設定
   - 仮想ネットワーク: `vnet-bicep-dev`
   - サブネット: `snet-be-integration`
4. OK

### 6-3. 全送信トラフィックの VNet 経由設定

VNet 統合後、すべての送信トラフィックが VNet を経由するよう設定する。

1. 各 WebApp → 左メニュー「構成」→「全般設定」
2. 「すべてのサイトのルートを VNet 経由」を**有効**にする
   - または、アプリ設定で `WEBSITE_VNET_ROUTE_ALL = 1` を追加

---

## Step 7: PostgreSQL Flexible Server

### 前提条件

- Step 2: VNet + サブネット
- Step 4: Private DNS Zone（privatelink.postgres.database.azure.com）

### 作成手順

1. Azure Portal →「リソースの作成」→「Azure Database for PostgreSQL フレキシブル サーバー」→ 作成
2. 基本タブ
   - リソースグループ: 既存のリソースグループを選択
   - サーバー名: `psql-bicep-dev`
   - リージョン: Japan East
   - PostgreSQL バージョン: 16（推奨最新）
   - ワークロードの種類: 開発（dev 環境のため）
   - 認証方法: PostgreSQL と Microsoft Entra 認証
   - 管理者ユーザー名: 任意（Key Vault に保存すること）
   - パスワード: 任意（Key Vault に保存すること）
3. ネットワークタブ
   - 接続方法: **プライベート アクセス（VNet 統合）**
   - 仮想ネットワーク: `vnet-bicep-dev`
   - サブネット: `snet-private-endpoints`
   - プライベート DNS ゾーン: `privatelink.postgres.database.azure.com`
4. セキュリティタブ
   - データ暗号化: デフォルトのまま
5. 確認および作成 → 作成

### 作成後の作業

- 管理者ユーザー名とパスワードを Key Vault のシークレットに保存する
- BE WebApp の Managed Identity に対して PostgreSQL の接続権限を付与する
- 左メニュー「サーバー パラメーター」から必要に応じて設定を調整する
- 左メニュー「診断設定」→ Log Analytics (`logAna-bicep-dev`) にログを送信する設定を追加

---

## Step 8: App Configuration

### 前提条件

- Step 2: VNet + サブネット
- Step 4: Private DNS Zone（privatelink.azconfig.io）

### 作成手順

1. Azure Portal →「リソースの作成」→「App Configuration」を検索 → 作成
2. 基本タブ
   - リソースグループ: 既存のリソースグループを選択
   - リソース名: `appconfig-bicep-dev`
   - リージョン: Japan East
   - 価格レベル: Free（dev 環境）
3. 確認および作成 → 作成

### Private Endpoint の作成

1. 作成した App Configuration を開く → 左メニュー「ネットワーク」
2. 「プライベート エンドポイント接続」→「追加」
3. 基本タブ
   - 名前: `pe-bicep-dev-appconfig`
   - リージョン: Japan East
4. リソースタブ
   - 対象サブリソース: configurationStores
5. 仮想ネットワークタブ
   - 仮想ネットワーク: `vnet-bicep-dev`
   - サブネット: `snet-private-endpoints`
6. DNS タブ
   - プライベート DNS ゾーンとの統合: はい
   - DNS ゾーン: `privatelink.azconfig.io`
7. 確認および作成 → 作成

### パブリックアクセスの無効化

1. 左メニュー「ネットワーク」→ パブリック アクセス →「無効」に変更

### 作成後の作業

- FE / BE WebApp の System-assigned Managed Identity に「App Configuration データ閲覧者」ロールを付与する

---

## Step 9: VM（DevOps Self-hosted Agent）

### 前提条件

- Step 2: VNet + サブネット（snet-vm）
- Step 3: NSG（nsg-bicep-dev-vm）

### 作成手順

1. Azure Portal →「リソースの作成」→「仮想マシン」→ 作成
2. 基本タブ
   - リソースグループ: 既存のリソースグループを選択
   - 仮想マシン名: `vm-bicep-dev-devops`
   - リージョン: Japan East
   - イメージ: Ubuntu Server 22.04 LTS（推奨）
   - サイズ: Standard_B2s（dev 環境向け）
   - 認証の種類: SSH 公開キー
   - ユーザー名: 任意
3. ディスクタブ
   - OS ディスクの種類: Standard SSD
4. ネットワークタブ
   - 仮想ネットワーク: `vnet-bicep-dev`
   - サブネット: `snet-vm`
   - パブリック IP: **なし**
   - NIC ネットワーク セキュリティ グループ: なし（サブネットの NSG で制御するため）
5. 管理タブ
   - System-assigned Managed Identity: **有効にする**
6. 確認および作成 → 作成

### 作成後の作業

- Azure DevOps の Agent Pool にセルフホステッド エージェントとして登録する
- VM の Managed Identity に対して PostgreSQL への接続権限を付与する
- SSH 秘密鍵を Key Vault に保存する

---

## Step 10: Front Door + WAF Policy

### 前提条件

- Step 5: WebApp (FE) の Private Endpoint

### 10-1. WAF Policy の作成

1. Azure Portal →「リソースの作成」→「Web Application Firewall ポリシー」→ 作成
2. 基本タブ
   - ポリシーの対象: Azure Front Door
   - SKU: Premium（Private Endpoint バックエンド接続に必要）
   - ポリシー名: `wafpolicy-bicep-dev`
3. マネージド ルールタブ
   - マネージド ルール セットの追加 → Microsoft_DefaultRuleSet 2.1
   - マネージド ルール セットの追加 → Microsoft_BotManagerRuleSet 1.0
4. カスタム ルールタブ
   - ルールの追加:
     - ルール名: `AllowSpecificIPs`
     - 優先度: 100
     - 条件: リモート アドレス → 「次の値に含まれない」→ 許可する IP アドレスを入力
     - アクション: ブロック
5. ポリシー設定タブ
   - モード: 防止
6. 確認および作成 → 作成

### 10-2. Front Door の作成

1. Azure Portal →「リソースの作成」→「Front Door と CDN プロファイル」→ 作成
2. 「Azure Front Door」を選択
3. 基本タブ
   - リソースグループ: 既存のリソースグループを選択
   - 名前: `fd-bicep-dev`
   - SKU: **Premium**（Private Endpoint オリジン接続に必要）
4. エンドポイントタブ
   - エンドポイント名: `fd-bicep-dev-endpoint`
   - ルートの追加:
     - 名前: `route-default`
     - パターン: `/*`
   - オリジン グループの追加:
     - 名前: `origin-fe-webapp`
     - オリジンの追加:
       - 名前: `fe-webapp`
       - オリジンの種類: App Service
       - ホスト名: FE WebApp を選択
       - **Private Link を有効にする**: チェック
       - Private Link のリージョン: Japan East
       - 対象サブリソース: sites
   - WAF ポリシー: `wafpolicy-bicep-dev` を関連付け
5. 確認および作成 → 作成

### 作成後の作業

- Front Door が生成した Private Endpoint 接続を、FE WebApp 側で**承認**する
  - FE WebApp → ネットワーク → プライベート エンドポイント接続 → 承認
- FE WebApp のアクセス制限で、Front Door 以外のアクセスを拒否する
  - FE WebApp → ネットワーク → パブリック アクセス →「Front Door のインスタンス ID で制限」
- 左メニュー「診断設定」→ Log Analytics (`logAna-bicep-dev`) にアクセスログ・WAF ログを送信

---

## Step 11: Azure Bastion（任意）

VM に SSH 接続するための踏み台サービス。

### 前提条件

- Step 2: VNet + サブネット（AzureBastionSubnet）
- Step 3: NSG（nsg-bicep-dev-bastion）

### 作成手順

1. Azure Portal →「リソースの作成」→「Bastion」を検索 → 作成
2. 基本タブ
   - リソースグループ: 既存のリソースグループを選択
   - 名前: `bastion-bicep-dev`
   - リージョン: Japan East
   - SKU: Basic
   - 仮想ネットワーク: `vnet-bicep-dev`
   - サブネット: `AzureBastionSubnet`（自動選択される）
   - パブリック IP アドレス: 新規作成 → `pip-bastion-bicep-dev`
3. 確認および作成 → 作成

### 使い方

1. Azure Portal → VM `vm-bicep-dev-devops` を開く
2. 左メニュー「接続」→「Bastion」を選択
3. ユーザー名と SSH 秘密鍵を入力 → 接続

---

## Step 12: Azure Monitor アラート設定

### 前提条件

- Log Analytics (`logAna-bicep-dev`)
- Application Insights (`applicationInsights-bicep-dev`)

### 12-1. 各リソースの診断設定

以下のリソースに対して、診断設定を追加する。

各リソースを開く → 左メニュー「診断設定」→「診断設定を追加する」

| リソース | 送信するログ | 送信先 |
|---------|------------|--------|
| Front Door | AccessLog, WAFLog | logAna-bicep-dev |
| FE WebApp | AppServiceHTTPLogs, AppServiceConsoleLogs | logAna-bicep-dev |
| BE WebApp | AppServiceHTTPLogs, AppServiceConsoleLogs, AppServiceAppLogs | logAna-bicep-dev |
| PostgreSQL | PostgreSQLLogs, QueryStoreRuntime | logAna-bicep-dev |
| App Configuration | Audit, HttpRequest | logAna-bicep-dev |
| Key Vault | AuditEvent | logAna-bicep-dev |
| NSG (全て) | NSG Flow Logs | logAna-bicep-dev |

### 12-2. アクション グループの作成

1. Azure Portal →「モニター」→ 左メニュー「アラート」→「アクション グループ」→ 作成
2. 基本タブ
   - アクション グループ名: `ag-bicep-dev-notify`
   - 表示名: `通知グループ`
3. 通知タブ
   - 通知の種類: メール
   - メールアドレス: チームの通知先を入力
4. 確認および作成 → 作成

### 12-3. アラート ルールの作成（推奨）

| アラート | 条件 | 重要度 |
|---------|------|--------|
| WebApp 5xx エラー | Http5xx > 5（5分間） | 重大 (Sev 1) |
| WebApp 応答時間 | AverageResponseTime > 5秒 | 警告 (Sev 2) |
| DB CPU 使用率 | cpu_percent > 80% | 警告 (Sev 2) |
| DB ストレージ使用率 | storage_percent > 85% | 警告 (Sev 2) |

---

## 全体チェックリスト

全ステップ完了後、以下を確認する。

### ネットワーク疎通確認

- [ ] FE WebApp → BE WebApp (Private Endpoint 経由) が接続できること
- [ ] BE WebApp → PostgreSQL (Private Endpoint 経由) が接続できること
- [ ] VM → PostgreSQL (Private Endpoint 経由) が接続できること
- [ ] FE / BE WebApp → App Configuration (Private Endpoint 経由) が接続できること
- [ ] Front Door → FE WebApp が接続できること

### セキュリティ確認

- [ ] WebApp のパブリック アクセスが無効になっていること
- [ ] PostgreSQL のパブリック アクセスが無効になっていること
- [ ] App Configuration のパブリック アクセスが無効になっていること
- [ ] Key Vault のパブリック アクセスが無効になっていること
- [ ] Front Door の WAF で許可 IP 以外がブロックされること
- [ ] FE → DB への直接アクセスが NSG でブロックされること
- [ ] Key Vault にシークレットが移行され、App Settings から削除されていること

### 監視確認

- [ ] 全リソースの診断設定が Log Analytics に送信されていること
- [ ] Application Insights にテレメトリが表示されること
- [ ] アラートのテスト通知が受信できること
