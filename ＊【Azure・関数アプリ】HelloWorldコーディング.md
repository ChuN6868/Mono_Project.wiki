# 概要

AzureFunctionsはFEやBEと同じように、コードで作成し、パイプラインを使用してデプロイを行う流れである。<br>
ここでは、APIをたたくと文字列を返す、BEと同じような機能のHelloWorldまでの手順をまとめる。

## 手順

1. ClaudeCodeに下記のような依頼をして、ゼロベースから作成を行う
```txt
今回は、Javaのv21のランタイムスタックでAzureFunctionのリソースを作成しました。簡単なHelloWorld的な機能を作成してください。
```
2. 下記のようなフォルダ構成で作成が実行される
```
functions/
├── .gitignore                          # 必要に応じて除外
├── host.json                           # Functions ランタイム設定
├── local.settings.json                 # ローカル開発用設定（Git除外）
├── pom.xml                             # Maven 設定
└── src/main/java/com/demo/functions/
    └── HelloWorldFunction.java         # HTTP トリガー関数
```