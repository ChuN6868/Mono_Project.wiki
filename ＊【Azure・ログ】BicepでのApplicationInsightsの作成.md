[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

基本的に、設定値は`environment > devまたはprod.bicepparam`で設定する。

## main.bicepでの記述の順番

- ログアナのoutputを使用するため、ログアナは先に記述する必要あり
- アプリケーションインサイトのoutputを使用してWebAppsで紐づけるため、WebAppsよりは前に記述する必要あり

先：ログアナ > アプリケーションインサイト > AppService > WebApps：後

## 設定項目一覧

- サブスクリプション
  - Bicepのデプロイコマンドでリソースグループを指定しているため、それに紐づくサブスクが自動で設定
- リソースグループ
  - デプロイコマンドで指定
- リソース名（name）
  - environment > devまたはprod.bicepparamで設定
- リージョン（location）
  - 何も設定しなければデプロイコマンドで指定したリソースグループが紐づくリージョンが自動で設定
  - 明示的に設定するなら、environment > devまたはprod.bicepparamで`japaneast`を設定
- LogAnalyticsワークスペースのリソースID
  - LogAnalyticsモジュールで作成したoutputから渡す
- kind
  - Azure リソース共通のプロパティで、リソースの「種別」を示す。
  - Azure Portal での表示やアイコンが変わる程度で、機能的な差はありません（書かないとエラーになるらしい）。
  - 下記の値のいずれかを選択

値 | 用途
-- | --
'web' | Web アプリ向け
'ios' | iOS アプリ向け
'java' | Java アプリ向け
'other' | その他

- Application_Type
  - Application Insights 固有のプロパティ（書かないとエラーになるらしい）。
  - こちらも機能的な差はありません。以前は種類によってデフォルトで表示されるダッシュボードが異なっていましたが、現在は統一されています。
  - 下記の値のいずれかを選択

値 | 用途
-- | --
'web' | Web アプリ向け
'other' | その他
