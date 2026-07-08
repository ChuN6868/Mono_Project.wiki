[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

- AzurePortal上からドメインを取得することが可能
- このページでは、自前のドメインを割り当てる手順ではなくAzure内で作成したドメインを割り当てる手順のみまとめる

## 取得可能なドメイン一覧

- Azureで直接購入できるのは以下の9種類のみで、価格は**すべて一律 11.99 USD/年(約1,800円)**
- 「高い・安い」の差がそもそもない

TLD | 用途イメージ | 年額
-- | -- | --
.com | 商用・最も一般的 | 11.99 USD
.net | ネットワーク系・com の代替 | 11.99 USD
.org | 団体・非営利 | 11.99 USD
.biz | ビジネス | 11.99 USD
.in / .co.in | インド | 11.99 USD
.co.uk / .org.uk | イギリス | 11.99 USD
.nl | オランダ | 11.99 USD

このほかに Azure DNS ゾーンの費用(月額 約0.5 USD+クエリ課金、実質月数十円〜)が別途かかる。<br>
実用上、日本企業のプロジェクトでAzure内完結なら .com か .net の実質二択。

## ドメインの取得手順

1. AzurePortal上で「ドメイン」と検索し、「App Service ドメイン」をクリックする
<img width="798" height="406" alt="image" src="https://github.com/user-attachments/assets/bbe5e7c6-af1d-4a2e-ad89-9435edca28f1" />

2. 基本タブ
    - サブスク、リソースグループを選択
    - 希望のドメイン名(例: example.com)を入力して空きを確認
<img width="1206" height="859" alt="image" src="https://github.com/user-attachments/assets/eb7d47ae-0f5b-4429-8801-4a97d2cadd74" />

3. 連絡先情報(WHOIS登録用)を入力。「プライバシー保護」は無料で有効化できるのでオン推奨
4. 自動更新の有無を選択して購入(.com で年額 約12 USD)

購入すると、同じリソースグループに Azure DNS ゾーンが自動作成され、ネームサーバー設定も済んだ状態になる。<br>
外部レジストラでの作業は一切不要。

## 作成したドメインをWebAppsに割り当てる手順

1. 対象の Web App → 左メニュー「カスタムドメイン」→「カスタムドメインの追加」
2. ドメインプロバイダーで「App Service ドメイン」を選択すると、先ほど購入したドメインがプルダウンに出てきます
3. ルートドメイン(example.com)か サブドメイン(www.example.com など)を指定して「追加」
4. 同じ「カスタムドメイン」画面で、追加したドメインの状態が「セキュリティで保護されていません」になっています
5. 「バインドの追加」→ 証明書の種類で「App Service マネージド証明書(無料)」を選択 → TLS/SSLの種類は「SNI SSL」
6. 数分で発行・バインドされ、自動更新もAzureが行います

## 補足（Corsの修正）

BE側がJavaでCorsなどの設定をしている場合、FEのドメインを変更すると許可リストも修正する必要がある

1. BEのCorsの設定をしているファイルで、`.allowedOrigins`の箇所に対して、変更後のドメインを追記する