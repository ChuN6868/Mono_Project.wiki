# 概要

- AzureFunction用に作成したコードを、ローカル環境で動作させて検証させることができる。
- Core ToolsというAzureが提供するCLIツールを使用する
  - 「Azureクラウドの Functions ランタイムをローカルに再現する」というツール

## 環境構築手順

1. `npm install -g azure-functions-core-tools@4 --unsafe-perm true`を実行
2. `func --version`を実行し、バージョンが表示されることを確認