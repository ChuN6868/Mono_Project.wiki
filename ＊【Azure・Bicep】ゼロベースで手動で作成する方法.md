[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

テンプレートや既存のリソースを使用せず手動でファイルを作成していく場合の手順をまとめる。<br>
ここでは、無料で使用できるAppServiceのフリープランだけを作成する。

## 前提条件
Azure上にすでにサブスクリプションとリソースグループは作成済みであり、リソースグループの中にリソースを作成することを行う。<br>
下記のVSCode拡張機能はインストールされているものとする。

### VS Code拡張機能のインストール

下記の拡張機能をインストール（インストール後に出てくる画面は×閉じでよい）

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/d3ca6ef9-d771-479e-9129-cce6dd512e6e" />


## STEP1:フォルダおよびファイルの作成

下記の構造で作成を行う。各ファイルの中身は画面下の方にサンプルを用意した。

```
Bicep_Lesson/
├── .gitignore                          ← bicepparam を除外
├── main.bicep                          ← エントリーポイント
├── environments/
│   └── dev.bicepparam                  ← パラメータ（Git対象外）
└── modules/
    ├── app-service-plan.bicep          ← F1 Free プラン
    └── web-app.bicep                   ← Web App
```

## STEP2:プレビュー

```cmd
az deployment group what-if --resource-group <リソースグループ名> --template-file main.bicep --parameters environments/dev.bicepparam
```

オプション | 意味
-- | --
az deployment group | リソースグループスコープでデプロイ操作
what-if | 実際には作成せず、何が変わるかプレビューする
--resource-group <リソースグループ名> | デプロイ先のリソースグループ
--template-file main.bicep | 使用する Bicep ファイル
--parameters environments/dev.bicepparam | パラメータファイル

### 実行結果の見方

- 緑色文字のCreate（＋）で出力されたものは新規で作成されるもの
- グレー文字のIgnore（＊）で出力されたものは既存のリソース

## STEP3:デプロイ実行

`what-if`が`create`に変わっただけ。こちらは実際にリソースを作成する。<br>
※ここでは厳密にいうと、裏でBicepからARMテンプレートをビルドしてJSONファイルを作成しており、そのファイルを用いてデプロイが行われている。
※az loginをしていると他プロジェクトや環境などに想定外の操作をしてしまう恐れもあるので、心配ならaz loginはせずとも使用できるビルドコマンドまでを行い、デプロイ作業自体はAzurePortalのGUIで行う手もある。<br>
→「リソースグループ」→「オートメーション」→「テンプレートのエクスポート」→「ARMテンプレート」→「Deploy」→「テンプレートの編集」→JSONファイルの中身を張り付けて「保存」

```cmd
az deployment group create --resource-group <リソースグループ名> --template-file main.bicep --parameters environments/dev.bicepparam
```

## STEP4:削除（学習後）

既存RGなのでグループごと削除はしない。個別にリソースを削除します。

```
az resource delete --resource-group <リソースグループ名> --name app-bicep-lesson-dev-hogehoge --resource-type Microsoft.Web/sites
az resource delete --resource-group <リソースグループ名> --name plan-bicep-lesson-dev-hogehoge --resource-type Microsoft.Web/serverfarms
```

## 2回目以降のデプロイ時の挙動

### Bicep のデプロイは「宣言的」
「この状態にしてほしい」と宣言しているだけなので：
状況 | 動作
-- | --
リソースが存在しない | 新規作成
リソースが存在し、定義と同じ | 何もしない
リソースが存在し、定義と違う | 差分だけ更新

つまり何度実行しても同じ結果になります（冪等性）。これが IaC の大きなメリットです。

### 注意が必要なケース

操作 | 影響
-- | --
App Service Plan の tier 変更 | 一時的な再起動が発生する場合がある
リソース名の変更 | 旧リソース削除 + 新規作成 = ダウンタイム発生
Bicep からリソース定義を削除 | デフォルトでは削除されない（後述）

### デプロイモードの違い

モード | Bicep から定義を消したリソース
-- | --
Incremental（デフォルト） | 残る（安全）
Complete | 削除される（危険）

Bicep のデフォルトは Incremental なので、定義を消しても既存リソースは削除されません。

まとめると、名前の変更やデプロイモード Complete を使わない限り、稼働中の環境に対して安全にデプロイできます。本番運用では what-if で差分を確認してからデプロイするのが定石です。

## 各ファイルのサンプル（一応動くはず）

### main.bicepの中身

main.bicepには個別で設定する機微な情報はない

```bicep
// ============================================================
// main.bicep - エントリーポイント（最初に実行されるファイル）
// ============================================================
// このファイルの役割:
//   - デプロイに必要なパラメータを受け取る
//   - modules/ 内の各モジュールを呼び出してリソースを作成する
//   - デプロイ結果（output）を返す
//
// デプロイコマンド:
//   az deployment group create \
//     --resource-group <RG名> \
//     --template-file main.bicep \
//     --parameters environments/dev.bicepparam
// ============================================================

// ------------------------------------------------------------
// パラメータ（param）
// ------------------------------------------------------------
// デプロイ時に外部から値を受け取る変数。
// dev.bicepparam に定義した値がここに渡される。
// 「= resourceGroup().location」はデフォルト値。
// bicepparam で指定しなければこのデフォルト値が使われる。

@description('リージョン')
param location string = resourceGroup().location
// ↑ 型は string。デフォルトはリソースグループと同じリージョン。
//   例: japaneast, eastus など

@description('App Service Plan 名')
param appServicePlanName string
// ↑ デフォルト値なし = bicepparam での指定が必須

@description('Web App 名 - フロントエンド（グローバルで一意である必要あり）')
param webAppNameFrontend string
// ↑ FE用 Web App の名前は Azure 全体で一意でなければならない
//   （URL: https://<webAppNameFrontend>.azurewebsites.net になるため）

@description('Web App 名 - バックエンド（グローバルで一意である必要あり）')
param webAppNameBackend string
// ↑ BE用 Web App の名前も Azure 全体で一意でなければならない

// ------------------------------------------------------------
// モジュール呼び出し（module）
// ------------------------------------------------------------
// module = 別の bicep ファイルを呼び出す仕組み。
// 書式:
//   module <任意の名前> '<ファイルパス>' = {
//     name: '<デプロイ名>'    ← Azure上で表示されるデプロイ名
//     params: { ... }        ← モジュール側の param に渡す値
//   }

// App Service Plan を作成するモジュールを呼び出し
module appServicePlan 'modules/app-service-plan.bicep' = {
  name: 'appServicePlanDeployment'
  params: {
    location: location // このファイルの param をそのまま渡す
    appServicePlanName: appServicePlanName
  }
}

// FE用 Web App を作成するモジュールを呼び出し
module webAppFrontend 'modules/web-app.bicep' = {
  name: 'webAppFrontendDeployment'
  params: {
    location: location
    webAppName: webAppNameFrontend
    appServicePlanId: appServicePlan.outputs.appServicePlanId
    // ↑ 上の appServicePlan モジュールの output（作成結果）を参照。
    //   これにより「Web App → App Service Plan」の依存関係が自動解決され、
    //   App Service Plan が先に作成される。
  }
}

// BE用 Web App を作成するモジュールを呼び出し
module webAppBackend 'modules/web-app.bicep' = {
  name: 'webAppBackendDeployment'
  params: {
    location: location
    webAppName: webAppNameBackend
    appServicePlanId: appServicePlan.outputs.appServicePlanId
  }
}

// ------------------------------------------------------------
// 出力（output）
// ------------------------------------------------------------
// デプロイ完了後にターミナルに表示される値。
// 書式: output <名前> <型> = <値>

output webAppFrontendUrl string = webAppFrontend.outputs.webAppUrl
// ↑ デプロイ後、FE用 Web App の URL が表示される

output webAppBackendUrl string = webAppBackend.outputs.webAppUrl
// ↑ デプロイ後、BE用 Web App の URL が表示される

```

### app-service-plan.bicep

```bicep
@description('リージョン')
param location string

@description('App Service Plan 名')
param appServicePlanName string

resource appServicePlan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: appServicePlanName
  location: location
  sku: {
    name: 'F1'
    tier: 'Free'
  }
}

output appServicePlanId string = appServicePlan.id
```

### web-app.bicep

```bicep
@description('リージョン')
param location string

@description('Web App 名（グローバルで一意である必要あり）')
param webAppName string

@description('App Service Plan のリソースID')
param appServicePlanId string

resource webApp 'Microsoft.Web/sites@2023-12-01' = {
  name: webAppName
  location: location
  properties: {
    serverFarmId: appServicePlanId
    httpsOnly: true
  }
}

output webAppUrl string = 'https://${webApp.properties.defaultHostName}'

```

### dev.bicepparam

```bicepparam
using '../main.bicep'

param appServicePlanName = 'plan-bicep-lesson-dev-hogehoge' // ←任意の名前（変更可）
param webAppNameFrontend = 'app-bicep-lesson-dev-fe-hogehoge-20260314' // ←グローバルで一意が必要
param webAppNameBackend = 'app-bicep-lesson-dev-be-hogehoge-20260314'  // ←グローバルで一意が必要

```

### .gitignore

```
environments/
*.bicepparam
```