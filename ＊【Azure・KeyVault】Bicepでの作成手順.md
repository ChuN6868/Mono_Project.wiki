# 概要

BicepでKeyVaultを作成する場合は「鶏が先か、卵が先か」問題が発生するので、設計を考える必要がある。

## 方針

- IDプロバイダーなどのシークレットは平文でリポジトリに書きたくない
- Bicepの実行コマンドでシークレットを毎回入力したくない
- GitHubやDevOpsの変数になら、シークレットは書いてもよい（初回はどこかで必ず必要だから仕方ない）

## 目次

- [なぜ Key Vault を導入するのか](#なぜ-key-vault-を導入するのか)
- [設計上の経緯と判断](#設計上の経緯と判断)
- [アーキテクチャ](#アーキテクチャ)
- [Bicep ファイル構成](#bicep-ファイル構成)
- [デプロイ手順](#デプロイ手順)
- [Key Vault の料金](#key-vault-の料金)
- [注意事項](#注意事項)
- [用語解説](#用語解説)

---

## なぜ Key Vault を導入するのか

### 導入前の問題

Web App の認証（Google / Entra ID）にはクライアントシークレットが必要。
導入前は以下のいずれかの方法でシークレットを渡していた。

| 方法 | 問題 |
|------|------|
| bicepparam に直接記載 | Git リポジトリにシークレットが含まれる |
| デプロイ時にコマンドラインで渡す | Web App の appsettings に平文で保存される。毎回シークレットを渡す必要がある |

### 導入後

```
シークレットの保管: Key Vault（暗号化されたストレージ）
Web App からの参照: @Microsoft.KeyVault(SecretUri=...) 形式で実行時に取得
Bicep デプロイ:    シークレットのパラメータ不要
```

---

## 設計上の経緯と判断

### 1. シークレットを Bicep で管理するか、しないか

**判断: Bicep では管理しない（箱だけ作る）**

当初は Bicep でシークレットの格納まで行う設計だった。
しかし、Bicep はデプロイのたびにテンプレート全体を再適用するため、シークレットのパラメータを省略すると**空文字（デフォルト値）で上書き**されてしまう問題があった。

```
× Bicep でシークレットも管理する場合:
  → 毎回デプロイ時にシークレットをコマンドラインで渡す必要がある
  → 省略すると空で上書きされる

○ Bicep は箱だけ作り、シークレットは az コマンドで格納する場合:
  → 2回目以降のデプロイでシークレットのパラメータが不要
  → Key Vault 内のシークレットは Bicep の管理外なので上書きされない
```

### 2. 鶏が先か卵が先か問題

Key Vault のシークレット URI が Web App の設定に必要だが、シークレットをデプロイ後に格納するなら URI はまだ存在しないのでは？

**解決: Key Vault のシークレット URI は名前から決定論的に組み立てられる**

```
https://<Key Vault名>.vault.azure.net/secrets/<シークレット名>
```

Key Vault やシークレットが存在しなくても URI は事前に分かるため、Bicep のデプロイ時に URI を設定しておける。シークレットの実体はデプロイ後に格納すればよい。

### 3. クライアントID vs クライアントシークレットの扱い

| | クライアントID | クライアントシークレット |
|--|--------------|----------------------|
| 役割 | 「誰のアプリか」を識別する名札 | 「本当にそのアプリか」を証明するパスワード |
| 機密性 | 公開情報（ログインURLに含まれる） | 秘密情報 |
| 保管場所 | bicepparam に記載OK | Key Vault に格納 |

---

## アーキテクチャ

### 全体構成

```
┌─────────────────────────────────────────────────────┐
│ Resource Group                                       │
│                                                      │
│  ┌──────────────────┐                                │
│  │ App Service Plan  │ (F1 Free)                     │
│  │  ├── FE Google    │──┐                            │
│  │  ├── FE Entra ID  │──┤ マネージドID               │
│  │  └── BE (Java)    │  │                            │
│  └──────────────────┘  │                            │
│                         │ Key Vault 参照             │
│  ┌──────────────────┐  │ (@Microsoft.KeyVault)      │
│  │ Key Vault         │←─┘                            │
│  │  ├── GOOGLE-CLIENT-SECRET                         │
│  │  └── ENTRA-ID-CLIENT-SECRET                       │
│  └──────────────────┘                                │
│                                                      │
│  ┌──────────────────┐                                │
│  │ RBAC             │                                │
│  │  FE Google    → Key Vault Secrets User            │
│  │  FE Entra ID → Key Vault Secrets User             │
│  └──────────────────┘                                │
└─────────────────────────────────────────────────────┘
```

### シークレット取得の流れ

```
1. ユーザーが Web App にアクセス
2. Web App が認証プロバイダー（Google / Entra ID）にリダイレクト
3. 認証プロバイダーがシークレットを要求
4. Web App が appsettings の @Microsoft.KeyVault 参照を解決
5. Web App がマネージドID を使って Key Vault にアクセス
6. Key Vault が RBAC を確認し、シークレットを返す
7. 認証が完了し、ユーザーにアクセスを許可する
```

---

## Bicep ファイル構成

### ファイル一覧

```
infrastructure/bicep/
├── main.bicep                        # エントリーポイント
├── environments/
│   └── dev.bicepparam                # 環境別パラメータ
└── modules/
    ├── app-service-plan.bicep        # App Service Plan
    ├── key-vault.bicep               # Key Vault（箱のみ）
    └── web-app.bicep                 # Web App（認証・Key Vault 参照含む）
```

### 各ファイルの役割

#### main.bicep

- 全モジュールの呼び出しとパラメータの受け渡し
- Key Vault のシークレット URI を名前から組み立てて Web App に渡す
- RBAC（Web App → Key Vault のアクセス権）を定義

#### modules/key-vault.bicep

- Key Vault の箱だけを作成
- シークレットの格納は行わない（デプロイ後に手動）
- RBAC 認可方式を採用（アクセスポリシー方式より推奨）
- ソフトデリート: 7日間（検証用の最短設定）

#### modules/web-app.bicep

- Web App の作成（マネージドID 有効）
- 認証設定（Google / Entra ID）
- appsettings で `@Microsoft.KeyVault(SecretUri=...)` 形式のシークレット参照を設定

#### environments/dev.bicepparam

- 環境固有のパラメータ値
- クライアントID（公開情報）は記載OK
- シークレットは記載しない

---

## デプロイ手順

### Step 1: Bicep デプロイ（シークレットのパラメータは不要）

```bash
# what-if で事前確認
az deployment group create \
  --resource-group nakamura-poc \
  --template-file main.bicep \
  --parameters environments/dev.bicepparam \
  --what-if

# 問題なければデプロイ
az deployment group create \
  --resource-group nakamura-poc \
  --template-file main.bicep \
  --parameters environments/dev.bicepparam
```

この時点で以下が作成される:
- App Service Plan (F1)
- Web App x 3（FE Google, FE Entra ID, BE）
- Key Vault（箱のみ、シークレットは空）
- RBAC（Web App → Key Vault）

### Step 2: Key Vault にシークレットを手動格納（初回のみ）

```bash
# Google クライアントシークレット
az keyvault secret set \
  --vault-name kv-bicep-lesson-dev-20260314 \
  --name GOOGLE-CLIENT-SECRET \
  --value '<Google Cloud Console で取得したシークレット>'

# Entra ID クライアントシークレット
az keyvault secret set \
  --vault-name kv-bicep-lesson-dev-20260314 \
  --name ENTRA-ID-CLIENT-SECRET \
  --value '<Azure Portal で取得したシークレット>'
```

### Step 3 以降（2回目以降のデプロイ）

```bash
# Step 1 のコマンドだけでOK（シークレットの再指定は不要）
az deployment group create \
  --resource-group nakamura-poc \
  --template-file main.bicep \
  --parameters environments/dev.bicepparam
```

Key Vault 内のシークレットは Bicep の管理外なので上書きされない。

### シークレットを更新したい場合

```bash
# Step 2 のコマンドを再実行するだけ（Bicep の再デプロイは不要）
az keyvault secret set \
  --vault-name kv-bicep-lesson-dev-20260314 \
  --name GOOGLE-CLIENT-SECRET \
  --value '<新しいシークレットの値>'
```

---

## Key Vault の料金

| 項目 | 料金 |
|------|------|
| シークレット操作 | 10,000トランザクション あたり約$0.03 |
| 実質コスト | 個人開発なら月数円程度 |
| 無料枠 | なし（ただし金額が極めて小さい） |

---

## 注意事項

### ソフトデリート

Key Vault は削除後もソフトデリート期間中（本設定では7日間）は論理削除状態で残る。
同じ名前で再作成するとエラーになるため、完全に削除するにはパージが必要。

```bash
# 論理削除された Key Vault の一覧
az keyvault list-deleted

# パージ（完全削除）
az keyvault purge --name kv-bicep-lesson-dev-20260314
```

### RBAC の反映タイミング

RBAC のロール割り当てが反映されるまで最大数分かかる場合がある。
デプロイ直後に Web App から Key Vault を参照するとエラーになることがあるが、数分待てば解消される。

### Key Vault 名の制約

- Azure 全体でグローバルに一意
- 3〜24文字
- 英数字とハイフンのみ（先頭は英字）
- 連続するハイフン不可

---

## 用語解説

| 用語 | 説明 |
|------|------|
| **Key Vault** | Azure のシークレット（パスワード、APIキー等）を暗号化して安全に保管するサービス |
| **シークレット** | Key Vault に格納される秘密情報。キー名と値のペアで管理される |
| **マネージドID（システム割り当て）** | Azure が Web App 等のリソースに自動で付与するID。人間のアカウントの代わりにリソースが他のリソースにアクセスするために使用する |
| **RBAC（ロールベースアクセス制御）** | 「誰が」「何に対して」「何ができるか」を定義するアクセス制御方式。Key Vault では「アクセスポリシー方式」より推奨されている |
| **Key Vault Secrets User** | Azure 組み込みロールの1つ。Key Vault のシークレットを読み取ることができる（書き込みや削除はできない） |
| **@Microsoft.KeyVault 参照** | Web App の appsettings で使用する記法。実行時に Key Vault からシークレットの値を自動的に取得する。形式: `@Microsoft.KeyVault(SecretUri=https://...)` |
| **ソフトデリート** | Key Vault を削除しても即座に完全削除されず、一定期間（7〜90日）は復元可能な状態で残る仕組み。誤削除からの保護が目的 |
| **パージ** | ソフトデリート状態の Key Vault を完全に削除すること。パージ後は同じ名前で再作成可能 |
| **シークレット URI** | Key Vault 内のシークレットを一意に特定する URL。形式: `https://<vault名>.vault.azure.net/secrets/<シークレット名>` |
