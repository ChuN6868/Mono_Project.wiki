# 目次

※Azureリソース全般に言えることだが、一度作成したリソースのディスクやDB容量などダウングレード不可なものが存在する。<br>
※逆にSKUなどの性能はダウングレード可能なので、作成などには注意をして行うこと

## 最新情報の取得

MSDN（Microsoft Developer Network）というもので調べるのが良いらしい

## AzurePortalかAzureCLIか

- Azureの操作は、GUIで操作する「AzurePortal」か、CLIで操作する「AzurePortal」の二択
  - 基本的にはAzurePortalだけ触って操作できれば問題ないが、操作をスクリプト化したいなどの話であればAzureCLIの導入も検討
    - AzureCLIのインストール（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBCLI%E3%80%91AzureCLI%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)）

## Entra ID

- Entra IDの基本（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBEntra-ID%E3%80%91EntraID%E3%81%AE%E5%9F%BA%E6%9C%AC)）
  - 概要やプランについてまとめた
- テナントへのユーザー追加（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBEntra-ID%E3%80%91%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AE%E4%BD%9C%E6%88%90%EF%BC%86%E6%8B%9B%E5%BE%85)）
- EntraID組み込みロール一覧（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBEntra-ID%E3%80%91EntraID%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF%E3%83%AD%E3%83%BC%E3%83%AB%E4%B8%80%E8%A6%A7)）
- マネージドIDとは
- サービスプリンシバルとは

## 認証認可

- IAMとRBACの基本（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E8%AA%8D%E8%A8%BC%E8%AA%8D%E5%8F%AF%E3%80%91Azure-IAM-%E3%81%A8-RBAC-%E3%81%AE%E5%9F%BA%E6%9C%AC)）
  - 少し余談だが、サブスクリプションを複数割り当てられている場合は作業ミスを減らすために下記で表示させるサブスクリプションを制限するとよい
    - 「ヘッダーの歯車アイコン」→「既定のサブスクリプションフィルター」→「複数のサブスクが表示されるので、今、使用するものだけにチェックを入れる」
    - 開発環境と本番環境の両方が同時に表示されてしまうと誤操作に直結するため
- RBACの組み込みロール一覧（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E8%AA%8D%E8%A8%BC%E8%AA%8D%E5%8F%AF%E3%80%91RBAC-%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF%E3%83%AD%E3%83%BC%E3%83%AB%E4%B8%80%E8%A6%A7)）

## DevOps

- 組織の新規作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBDevOps%E3%80%91%E7%B5%84%E7%B9%94%E3%81%AE%E6%96%B0%E8%A6%8F%E4%BD%9C%E6%88%90)）
- 権限の管理方法（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBDevOps%E3%80%91%E6%A8%A9%E9%99%90%E3%81%AE%E7%AE%A1%E7%90%86%E6%96%B9%E6%B3%95)）
  - 組織へのユーザー追加手順もここ
- Boardsの設定（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBDevOps%E3%80%91Boards%E3%81%AE%E8%A8%AD%E5%AE%9A)）
- Reposの設定（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBDevOps%E3%80%91Repos%E3%81%AE%E8%A8%AD%E5%AE%9A)）
- Pipelinesの設定（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBDevOps%E3%80%91Pipelines%E3%81%AE%E8%A8%AD%E5%AE%9A)）
- ブランチポリシーの設定（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBDevOps%E3%80%91%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A)）
  - mainブランチへの直プッシュの禁止設定

## パイプライン

### パイプラインの設計

- CI・CDの思想や設計方法（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3%E3%80%91CI%E3%83%BBCD)）

### 実行環境の用意

1. VMの作成（未作成）
    - 作成手順は？どんな観点で性能を決めた？いくつ作成する？
    - VMのディスクサイズを増やす（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3%E3%80%91VM%E3%81%AE%E3%83%87%E3%82%A3%E3%82%B9%E3%82%AF%E5%A2%97%E9%87%8F)）

2. VM上にself-hosted Agentを作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3%E3%80%91self%E2%80%90hosted%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)）
    - そのままではジョブの処理は一つずつしかできない。並列化の方法は？
      - VMごと増やす
      - VMは1つのままで、その中のAgentを増やす（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3%E3%80%91%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%AE%E4%B8%A6%E5%88%97%E5%8C%96%EF%BC%88%E4%B8%80%E3%81%A4%E3%81%AEVM%E4%B8%8A%E3%81%AB%E8%A4%87%E6%95%B0%E3%81%AEAgent%EF%BC%89)）

## リソース

- リソースの構成例（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9%E3%80%91%E6%A7%8B%E6%88%90%E4%BE%8B)）

## ログ関連

- ログの基本（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%AD%E3%82%B0%E3%80%91%E3%83%AD%E3%82%B0%E3%81%AE%E5%9F%BA%E6%9C%AC)）
  - LogAnalyticsやApplicationInsight、ストアカといったログ関連のリソースの基本情報をまとめた
  - AzureMonitorの記載を忘れていたので作成したい（リンク未作成）
  - Azureインフラのログをログアナに送るには、diagnosticSettingsのリソースが必要（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%AD%E3%82%B0%E3%80%91diagnosticSettings%E3%81%AE%E5%9F%BA%E6%9C%AC)）
- リソースの作成
  - Azure Portal上でのLogAnalyticsの作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%AD%E3%82%B0%E3%80%91AzurePortal%E3%81%A7%E3%81%AELogAnalytics%E3%81%AE%E4%BD%9C%E6%88%90)）
  - Azure Portal上でのApplicationInsightsの作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%AD%E3%82%B0%E3%80%91AzurePortal%E3%81%A7%E3%81%AEApplicationInsights%E3%81%AE%E4%BD%9C%E6%88%90)）
  - BicepでのLogAnalytics作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%AD%E3%82%B0%E3%80%91Bicep%E3%81%A7%E3%81%AELogAnalytics%E3%81%AE%E4%BD%9C%E6%88%90)）
  - BicepでのApplicationInsights作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%AD%E3%82%B0%E3%80%91Bicep%E3%81%A7%E3%81%AEApplicationInsights%E3%81%AE%E4%BD%9C%E6%88%90)）
- ApplicationInsightsからアラートを飛ばす仕組み（要調査）

## ストレージアカウント

- 特徴
  - 無料枠は無い
  - Blob Storageを使用して、長期間のログを安く保管するために使用する
- リソースの作成
  - AzurePortal上でのストレージアカウント作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%82%B9%E3%83%88%E3%82%A2%E3%82%AB%E3%80%91AzurePortal%E3%81%A7%E3%81%AE%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90)）
  - Bicep上でのストレージアカウント作成

## IaC

Azureリソースの構築をコードで行う方法として、「ARMテンプレート」「Bicep」「Terraform」などがある。<br>
実務では、BicepかTerraformの二択になることがほとんど。

- ARMテンプレート
  - Bicepの前身で、JSONで記述する。
  - Bicepの方が基本的に上位互換となるので、新規プロジェクトで選択肢に上がることは無い。
  - Azure専用
  - MicroSoft提供

- Bicep
  - 要約
    - ARMテンプレートの後継。
    - 簡潔な独自構文でAzureリソースを宣言的に記述でき、デプロイ時に自動的にARM JSONに変換される。
    - Azure専用であり、Azure専用でシンプルにやりたいならおすすめ。
    - MicroSoft提供
  - 使用するための前提条件
    - Bicepを使用するための準備（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBBicep%E3%80%91%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6%E3%81%AE%E6%BA%96%E5%82%99)）
  - 作成方法
    - ゼロから全て手動で（AIを参考）（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBBicep%E3%80%91%E3%82%BC%E3%83%AD%E3%83%99%E3%83%BC%E3%82%B9%E3%81%A7%E6%89%8B%E5%8B%95%E3%81%A7%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)）
    - 公式のテンプレートを用いる方法
    - 既存リソースからエクスポートする方法（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBBicep%E3%80%91%E6%97%A2%E5%AD%98%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%8B%E3%82%89%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)）
    - VS Code拡張機能を入れて手動で作成する方法

- Terraform
  - 業界シェアが最も大きい
  - マルチクラウド対応（AWS/Azure/GCP）のため、マルチクラウドを扱う場合や、チームに経験者がいる場合はおすすめ。
  - HashiCorp提供

## App Service Plan (Web Apps)

App Service Planという課金体系（Free, Basic, Standard, Premium, Isolated）があり、そのプランに対して複数のWebAppsを紐づけることが可能。<br>

- 特徴
  - フリープランあり
  - 課金はAppServiceに対してであり、WebAppsはそのプランの中で動かすものである
  - 一つのAppServiceの中で複数のWebAppsを動かすこともできる
    - アプリを増やしても料金は増えないが、CPU・メモリを分け合うことになる
    - 負荷が高い場合はPlanのスケールアップか、AppServicePlan自体を増設して分けることが推奨
- プラン
  - 各プランごとの詳細（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBAppService%E3%80%91%E5%90%84%E3%83%97%E3%83%A9%E3%83%B3%E3%81%94%E3%81%A8%E3%81%AE%E8%A9%B3%E7%B4%B0)）
- 設定項目
  - AppService（リンク未作成）
  - WebApps
    - IDプロバイダーの認証（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBWebApps%E3%80%91ID%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E8%AA%8D%E8%A8%BC)）
    - ランタイムスタックの設定（[コミットのリンク](https://github.com/ChuN6868/Mono_Project/commit/92b56a186bd882ba558bdba126c749ef44d84db0)）
      - WebAppsに対して、node20やjava17などを設定する
    - Java Web サーバーのスタックについて（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBWebApps%E3%80%91Java-Web-%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E3%82%B9%E3%82%BF%E3%83%83%E3%82%AF)）
      - SpringBootで設定したJarかWarかによって選択するものが異なってくる
- デプロイ
  - デプロイ方法（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBWebApps%E3%80%91%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E6%96%B9%E6%B3%95)）
- その他
  - クォータ不足による作成エラー対応（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBWebApps%E3%80%91%E3%82%AF%E3%82%A9%E3%83%BC%E3%82%BF%E4%B8%8D%E8%B6%B3%E3%81%AB%E3%82%88%E3%82%8B%E4%BD%9C%E6%88%90%E3%82%A8%E3%83%A9%E3%83%BC%E5%AF%BE%E5%BF%9C)）

## Front Door

何ができるかや、設定項目などをまとめていく

- 特徴
  - フリープランなし（むしろ高額）
  - WAF ポリシーを作成して Front Door にアタッチすることができる
  - VNetの外に配置する
  - FEへの画面描画のアクセス、BEへの登録処理など、ブラウザからの操作はすべてFrontDoorを経由する

## Application Gateway

- 特徴
  - FrontDoorとできることは似ている
    - WAFの適応
    - IP制限などなど
  - VNetの中に配置する
  - FrontDoorと併用してセキュリティを強固にすることもある

## App Configuration (Feature Flag)

何ができるかや、設定項目などをまとめていく

- 特徴
  - フリープランあり
  - 主目的はアプリ設定値の一元管理
  - FeatureFlag、環境設定、閾値、URLなどのデータ管理ができる
  - 「キー＋値(＋ラベル)」による管理を行っている（以下、開発環境のAPI先の例）
    - Key:
      - Api:BaseUrl
    - value:
      - https://api-dev.example.com
    - Label:
      - dev
  - 機密情報を保持するなら「AzureKeyVault」の方が適している
    - これら２つは競合ではなく併用することもできる
    - その場合はシークレット等はKeyVaultに置き、AppConfigurationには「KeyVault参照」を置く

## Azure Key Vault

- 特徴
  - フリープランは無いが、ほぼゼロ円くらいの格安
  - シークレットなど機密情報の管理ができ、ローカルなどの外部からも参照することができる
- リソースの作成
  - AzurePortal上でのリソース作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBKeyVault%E3%80%91AzurePortal%E3%81%A7%E3%81%AE%E4%BD%9C%E6%88%90%E6%89%8B%E9%A0%86)）
  - Bicepでのリソース作成（リンク作成中）
- シークレットの格納
  - 「共同作成者」では権限が足りず、RBACで適切な権限が割り当てられてないと作業ができない

- 注意点
  - 「Key Vault マネージド HSM」という別サービスがあり、こちらは非常に高額なので間違えないように
  - 「キーコンテナ」が一般的なKeyVaultのサービス
<img width="528" height="239" alt="image" src="https://github.com/user-attachments/assets/275b3768-cf51-4014-b8b1-ed8d070781a9" />


## ネットワーク

- 特徴
  - 基本無料らしい
    - VNet関連の料金（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%80%91VNet%E9%96%A2%E9%80%A3%E3%81%AE%E6%96%99%E9%87%91)）
  - ネットワークの基本（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%80%91%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E5%9F%BA%E6%9C%AC)）
  - リソースのVNet内外の分類（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%80%91%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AEVNet%E5%86%85%E5%A4%96%E3%81%AE%E5%88%86%E9%A1%9E)）
  - NSGの基本（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%80%91NSG%E3%81%AE%E5%9F%BA%E6%9C%AC)）
  - NSGのベストプラクティス（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%80%91NSG%E3%81%AE%E3%83%99%E3%82%B9%E3%83%88%E3%83%97%E3%83%A9%E3%82%AF%E3%83%86%E3%82%A3%E3%82%B9)）
- 構成例
  - DBだけプライベートにする最低限構成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%80%91%E6%9C%80%E4%BD%8E%E9%99%90%E6%A7%8B%E6%88%90)）

## Cloud Shell

- Cloud Shellの概要（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBCloudShell%E3%80%91%E6%A6%82%E8%A6%81%EF%BC%88%E5%88%9D%E5%AD%A6%E8%80%85%E5%90%91%E3%81%91%E8%A7%A3%E8%AA%AC%EF%BC%89)）
- Cloud Shellの構築（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBCloudShell%E3%80%91%E6%A7%8B%E7%AF%89)）

## Azure Container Registry

フリープランはなく、約 $5/月のBasicプランが最安

## Azure Container Instances

フリープランはなく、従量課金制

## Azure Functions

- 基本情報
  - プラン
    - 無料枠あり（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91%E7%84%A1%E6%96%99%E6%9E%A0)）
  - トリガーの種類（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91%E3%83%88%E3%83%AA%E3%82%AC%E3%83%BC%E3%81%AE%E7%A8%AE%E9%A1%9E)）

- 作成方法
  - AzurePortal上からの作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91AzurePortal%E3%81%A7%E3%81%AEAzureFunctions%E3%81%AE%E4%BD%9C%E6%88%90)）
- コーディング関連
  - HTTPトリガーのHelloWorldのコーディング（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91HelloWorld%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)）
  - ローカルでの検証環境（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%A7%E3%81%AE%E6%A4%9C%E8%A8%BC%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)）
  - DBとの接続（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91DB%E3%81%A8%E3%81%AE%E6%8E%A5%E7%B6%9A)）
  - TimerTriggerのHelloWorldのコーディング（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91TimerTrigger%E3%81%AEHelloWorld%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)）
    - TimerTriggerにはAzureStorageが必須で、ローカルでもその環境を用意する必要がある（Azurite）

## Azure SQL Database

無料枠が用意されています。
項目 | 無料枠
-- | --
vCore | 1 vCore
ストレージ | 32 GB
期間 | 毎月、永続的に無料

※サーバーレスの General Purpose tier で、1サブスクリプションにつき1つ

## Azure Database for PostgreSQL

- 作成方法
  - [手順未作成]()
  - 照合順序
    - ソート順などを適応する際に、何を基準にソートするか設定する箇所
    - AzurePortalのPostgresリソース > 設定 > データベース > 追加
    - <img width="437" height="268" alt="image" src="https://github.com/user-attachments/assets/de8b9222-96ed-4b26-9889-5b9d82768ca4" />
    - 照合順序はサーバー作成時に決めるのではなく、データベース作成時に設定する
      - サーバー作成時にデフォルトで作成される`postgres`DBは`en_US.utf8`で固定
      - それ以降の自作するデータベースは`CREATE DATABASE`コマンドのオプションで設定可能

```sql
CREATE DATABASE mydb
  ENCODING='UTF8'
  LC_COLLATE='ja_JP.utf-8'
  LC_CTYPE='ja_JP.utf-8'
  TEMPLATE='template0';
```

- ネットワーク制御
  - IPアドレスによる制御（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBPostgres%E3%80%91IP%E3%82%A2%E3%83%89%E3%83%AC%E3%82%B9%E3%81%AB%E3%82%88%E3%82%8B%E5%88%B6%E5%BE%A1)）
    - パブリックアクセスの場合
  - VNetによる制御（未作成）
    - プライベートアクセスの場合

## Azure Cosmos DB

 無料レベル（Free Tier）が用意されています。

無料枠の内容
項目 | 無料枠
-- | --
RU/秒 | 1,000 RU/s
ストレージ | 25 GB

永続的に無料（12か月限定ではない）です。

- 制限事項
  - 1つの Azure サブスクリプションにつき1つの無料レベル Cosmos DB アカウントのみ
  - 無料枠を超えた分は通常料金で課金される
  - 作成時に「Free Tier Discount」を有効にする必要がある（後から変更不可）

## Azure Cognitive Service

Azureの顔認証を行うサービス

## AI

- リソースの種類
  - AzureOpenAI（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBAI%E3%80%91AzureOpenAI)）
    - OpenAIのGPT系モデル（文章生成・対話・要約・画像理解など）を、Azureのセキュリティ・認証・リージョン管理の枠組みでAPI経由で使えるようにする
  - AzureDocumentIntelligence
    - ドキュメントの読み取り
  - AzureAISearch
    - SharePointなどの中に配置されたデータファイルをナレッジとしてAIで取得したい時使用
  - MicrosoftFaundry
    - その他のAIリソースを一元管理するためのリソース
    - 少なくとも単一のAI機能を使いたいだけなら過剰装備であり、その単一のAIリソースを作成した方がよい
    - 複数のAI機能を使う場合でも必須ではなく、単に「原稿を生成する」「音声にする」という決まった処理ではなく、AIが状況に応じて次に何をするか自分で判断する「エージェント」的な処理が必要になったら、Foundryの Agent Service が活きてきます。
      - 例えば「生成した原稿の質が低ければ自動で書き直しを指示する」といった自律的なループです。
    - 今どきはAIに関するナレッジはこのリソース一つで解決できる
  - 音声サービス（Speech Service）
    - 文字情報から音声を生成できるサービス
      - AI機能が組み込まれており、抑揚など不自然にならないように生成してくれる

- 構築例
  - それっぽい例をもとにしたAI使用例（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBAI%E3%80%91%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9%E4%BD%BF%E7%94%A8%E4%BE%8B)）


## App Service ドメイン

Azure内で、ドメインを取得することが可能

- ドメインの作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBAppService%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%80%91%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%81%AE%E4%BD%9C%E6%88%90)）
  - ドメインの取得
  - 作成したドメインをWebAppsに紐づけ