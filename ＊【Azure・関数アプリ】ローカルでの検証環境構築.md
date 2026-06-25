[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

- AzureFunction用に作成したコードを、ローカル環境で動作させて検証させることができる。
- Core ToolsというAzureが提供するCLIツールを使用する
  - 「Azureクラウドの Functions ランタイムをローカルに再現する」というツール

## 環境構築手順

1. `npm install -g azure-functions-core-tools@4 --unsafe-perm true`を実行
2. `func --version`を実行し、バージョンが表示されることを確認

## ローカル実行手順

1. `cd functions`などのコマンドで、作成したフォルダへ移動する
2. `mvn clean package`でビルドする
    - ビルドされたファイルが作成される
3. `mvn azure-functions:run`でローカル起動する
4. `http://localhost:7071/api/HelloWorld?name=Keiya`でブラウザからアクセスする
