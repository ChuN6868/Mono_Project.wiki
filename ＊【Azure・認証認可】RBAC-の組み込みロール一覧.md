[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

> AI作成なので情報の正確性には注意<br>
> Azure には250以上の組み込みロールがあり、ここでは主要なものを抜粋

※Azureの「EntraIDロール」と「RBACロール」は全くの別物なので注意！

## RBACのロール割り当てイメージ

RBAC の割り当て = 「誰に × 何を × どこで」で設定する

```
誰に:
  ├── ユーザー
  ├── グループ
  ├── サービスプリンシパル（外部アプリ用）
  └── マネージドID（Azure リソース用）

何を:
  └── ロール（所有者、共同作成者、Key Vault Secrets User 等）

どこで:
  ├── 管理グループ
  ├── サブスクリプション
  ├── リソースグループ
  └── 個別リソース（Key Vault 単体、Web App 単体 等）
```

## 全体管理系

| ロール | できること |
|--------|----------|
| **所有者 (Owner)** | 全操作 + ロール割り当て |
| **共同作成者 (Contributor)** | 全操作（ロール割り当て以外） |
| **閲覧者 (Reader)** | 読み取りのみ |
| **ユーザーアクセス管理者** | ロール割り当ての管理のみ |

---

## Key Vault 系

| ロール | できること |
|--------|----------|
| **Key Vault Administrator** | Key Vault の全操作 |
| **Key Vault Secrets Officer** | シークレットの CRUD |
| **Key Vault Secrets User** | シークレットの読み取りのみ |
| **Key Vault Certificates Officer** | 証明書の CRUD |
| **Key Vault Crypto Officer** | キーの CRUD |
| **Key Vault Crypto User** | キーで暗号化・復号のみ |
| **Key Vault Reader** | Key Vault のメタデータ読み取り（値は読めない） |

---

## App Service / Web App 系

| ロール | できること |
|--------|----------|
| **Website Contributor** | Web App の管理（作成・設定変更・削除） |
| **Web Plan Contributor** | App Service Plan の管理 |

---

## ストレージ系

| ロール | できること |
|--------|----------|
| **Storage Account Contributor** | ストレージアカウントの管理 |
| **Storage Blob Data Owner** | Blob の全操作 + アクセス制御 |
| **Storage Blob Data Contributor** | Blob の読み書き削除 |
| **Storage Blob Data Reader** | Blob の読み取りのみ |
| **Storage Queue Data Contributor** | キューの読み書き削除 |
| **Storage Queue Data Reader** | キューの読み取りのみ |
| **Storage Table Data Contributor** | テーブルの読み書き削除 |
| **Storage Table Data Reader** | テーブルの読み取りのみ |
| **Storage File Data SMB Share Contributor** | ファイル共有の読み書き削除 |
| **Storage File Data SMB Share Reader** | ファイル共有の読み取りのみ |

---

## ネットワーク系

| ロール | できること |
|--------|----------|
| **Network Contributor** | ネットワークリソースの全管理 |
| **DNS Zone Contributor** | DNSゾーンの管理 |
| **Private DNS Zone Contributor** | プライベートDNSゾーンの管理 |

---

## データベース系

| ロール | できること |
|--------|----------|
| **SQL DB Contributor** | SQL Database の管理（データアクセス以外） |
| **SQL Server Contributor** | SQL Server の管理 |
| **SQL Security Manager** | SQL のセキュリティポリシー管理 |
| **Cosmos DB Account Reader** | Cosmos DB の読み取り |
| **Cosmos DB Operator** | Cosmos DB の管理（データアクセス以外） |
| **DocumentDB Account Contributor** | Cosmos DB アカウントの管理 |

---

## 仮想マシン系

| ロール | できること |
|--------|----------|
| **Virtual Machine Contributor** | VM の管理 |
| **Virtual Machine Administrator Login** | VM に管理者としてログイン |
| **Virtual Machine User Login** | VM に一般ユーザーとしてログイン |
| **Disk Backup Reader** | ディスクバックアップの読み取り |
| **Disk Restore Operator** | ディスクの復元 |

---

## コンテナー系

| ロール | できること |
|--------|----------|
| **AcrPull** | コンテナーレジストリからイメージ Pull |
| **AcrPush** | コンテナーレジストリへイメージ Push |
| **AcrDelete** | レジストリのイメージ削除 |
| **Azure Kubernetes Service Cluster Admin** | AKS クラスターの管理者 |
| **Azure Kubernetes Service Cluster User** | AKS クラスターのユーザー |

---

## 監視・ログ系

| ロール | できること |
|--------|----------|
| **Monitoring Contributor** | 監視設定の管理 |
| **Monitoring Reader** | 監視データの読み取り |
| **Log Analytics Contributor** | ログの管理 |
| **Log Analytics Reader** | ログの読み取り |
| **Application Insights Component Contributor** | Application Insights の管理 |

---

## Entra ID / セキュリティ系

| ロール | できること |
|--------|----------|
| **Security Admin** | セキュリティポリシーの管理 |
| **Security Reader** | セキュリティ情報の読み取り |
| **Managed Identity Operator** | マネージドIDの割り当て |
| **Managed Identity Contributor** | マネージドIDの作成・削除 |

---

## DevOps / デプロイ系

| ロール | できること |
|--------|----------|
| **DevTest Labs User** | DevTest Labs の VM 起動・停止・再起動 |
| **Lab Creator** | ラボの作成 |
| **Blueprint Contributor** | ブループリントの管理 |
| **Resource Policy Contributor** | リソースポリシーの管理 |

---

## 設計の考え方

| 原則 | 内容 |
|------|------|
| **最小権限の原則** | 必要最低限のロールだけ付与する |
| **所有者は避ける** | 可能な限り共同作成者 + 必要なロールで代替する |
| **スコープを限定** | サブスクリプション全体ではなく、リソースグループ単位で付与する |
