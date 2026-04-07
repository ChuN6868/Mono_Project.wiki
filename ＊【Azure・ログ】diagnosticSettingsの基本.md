[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

- WebAppsのログをすべてログアナに送るには、アプリケーションインサイトだけでは不足している。
- 「Azureインフラとして何が起きたか」のログを取得するためにはdiagnosticSettingsが必要。
- これ単独のリソースとして作成するものではなく、WebAppsやPostgreSQLなどの親リソースの配下に作成する形態（[リンク](https://learn.microsoft.com/ja-jp/azure/azure-monitor/platform/diagnostic-settings?tabs=portal)）

## 料金

設定自体は無料

- リソース作成・設定に料金はかからない
- ただしログデータがログアナに蓄積されると、ログアナ同様に5GB/月超過分から課金

## diagnosticSettingsの役割・特徴

- ほぼすべてのAzureリソースに設定できる
- Azureリソースが出すプラットフォームログをLogAnalyticsやストアカに転送する汎用の仕組み
  - WebApps、DBなどは基本的にログアナとストアカに転送する
  - ApplicationInsightsは内部ですでにログアナに送っているので、二重取り込みにならないようにストアカだけに送る
- 各リソースの「監視 > 診断設定」から設定が可能
  - 診断設定を作成すると、そのリソースに対応するdiagnosticSettings（診断設定）のリソースが生成されるらしい

例）
- WebApps
- Azure SQL
- Key Vault

などなど

### ApplicationInsightsとのすみ分け

役割が異なるので一般的に両方が必要である。

- ApplicationInsights
  - 対象はアプリ
  - コードの中の動きを見る
- diagnosticSettings
  - 対象はAzureリソース全般
  - インフラの動きを見る

一言でいうなら、ApplicationInsights＝「アプリ内部」、diagnositcSettings＝「Azureインフラ」