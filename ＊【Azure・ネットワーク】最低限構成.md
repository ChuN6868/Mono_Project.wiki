# 概要

WebApps（FE）・WebApps（BE）・PostgreSQL（DB）構成において、DBへのパブリックアクセスを遮断し、BE経由のプライベートアクセスのみに限定する手順。

**構成イメージ：** FE（Web App）→ BE（Web App）→ VNet経由 → PostgreSQL（プライベートのみ）

---

## ステップ1：VNetとサブネットを作成

Azureポータル → 「仮想ネットワーク」→ 作成

<img width="346" height="223" alt="image" src="https://github.com/user-attachments/assets/14d0a232-8429-4441-9055-3dad53557c97" />


| 項目 | 例 |
|---|---|
| アドレス空間 | `10.0.0.0/16` |
| サブネット①（BE統合用） | `10.0.1.0/24` |
| サブネット②（Private Endpoint用） | `10.0.2.0/24` |

---

## ステップ2：BackendのWeb AppにVNet統合を設定

```
BE Web App → ネットワーク → 送信トラフィック → VNet統合 → 追加

→ ステップ1で作ったVNetの「BE統合用サブネット」を選択
```

<img width="671" height="398" alt="image" src="https://github.com/user-attachments/assets/bb737b18-f8a0-48bd-8c94-a8082ec8dd6e" />

> FEはDBに直接つながないので不要

---

## ステップ3：PostgreSQLにPrivate Endpointを作成

  

```

PostgreSQL → ネットワーク → プライベートエンドポイント → 追加

→ VNet：ステップ1のVNet

→ サブネット：「Private Endpoint用サブネット」

→ プライベートDNSゾーンと統合：「はい」

```

  

---

  

## ステップ4：PostgreSQLのパブリックアクセスを無効化

  

```

PostgreSQL → ネットワーク → パブリックアクセス → 「無効」に変更

→ 保存

```

  

---

  

## 確認ポイント

  

- BEのアプリがDBに接続できるか確認（接続文字列の変更は不要、ホスト名はそのまま使える）

- FEはBEのAPIを経由してDBにアクセスするので、FEのVNet統合は不要

- Private DNS Zoneの統合を「はい」にしておけば、名前解決は自動で設定される

  

---

  

## 注意

PostgreSQLが **Flexible Server** か **Single Server** かによって画面が若干異なる。

## 補足

```
【最低限】
Internet → FE → BE → (VNet) → DB（Private）

【強化版】
Internet → Azure Front Door/WAF
         → FE（VNet統合）
         → BE（アクセス制限付き）
         → Azure Firewall
         → DB（Private / Managed Identity認証）
              ↑
         Key Vaultで接続情報管理
         Defender for Cloudで監視
```