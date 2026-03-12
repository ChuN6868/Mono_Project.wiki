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

`what-if`が`create`に変わっただけ。こちらは実際にリソースを作成する。

```cmd
az deployment group create --resource-group <リソースグループ名> --template-file main.bicep --parameters environments/dev.bicepparam
```

## STEP4:削除（学習後）

既存RGなのでグループごと削除はしない。個別にリソースを削除します。

```
az resource delete --resource-group <リソースグループ名> --name app-bicep-lesson-dev-hogehoge --resource-type Microsoft.Web/sites
az resource delete --resource-group <リソースグループ名> --name plan-bicep-lesson-dev-hogehoge --resource-type Microsoft.Web/serverfarms
```

## サンプル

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

@description('Web App 名（グローバルで一意である必要あり）')
param webAppName string
// ↑ Web App の名前は Azure 全体で一意でなければならない
//   （URL: https://<webAppName>.azurewebsites.net になるため）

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
    location: location                   // このファイルの param をそのまま渡す
    appServicePlanName: appServicePlanName
  }
}

// Web App を作成するモジュールを呼び出し
module webApp 'modules/web-app.bicep' = {
  name: 'webAppDeployment'
  params: {
    location: location
    webAppName: webAppName
    appServicePlanId: appServicePlan.outputs.appServicePlanId
    // ↑ 上の appServicePlan モジュールの output（作成結果）を参照。
    //   これにより「Web App → App Service Plan」の依存関係が自動解決され、
    //   App Service Plan が先に作成される。
  }
}

// ------------------------------------------------------------
// 出力（output）
// ------------------------------------------------------------
// デプロイ完了後にターミナルに表示される値。
// 書式: output <名前> <型> = <値>

output webAppUrl string = webApp.outputs.webAppUrl
// ↑ デプロイ後、作成された Web App の URL が表示される
//   例: https://app-bicep-lesson-dev.azurewebsites.net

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

param appServicePlanName = 'plan-bicep-lesson-dev-hogehoge'  // ←任意の名前（変更可）
param webAppName = 'app-bicep-lesson-dev-hogehoge'           // ←グローバルで一意が必要

```

### .gitignore

```
environments/
*.bicepparam
```