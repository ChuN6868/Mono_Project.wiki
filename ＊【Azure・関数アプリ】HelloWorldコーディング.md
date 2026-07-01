[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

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
3. [ローカルでの実行手順](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%A7%E3%81%AE%E6%A4%9C%E8%A8%BC%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)を参考に実行する