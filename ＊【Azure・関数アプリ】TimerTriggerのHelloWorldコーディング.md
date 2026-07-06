[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

特定の時刻になった際に、テーブルにデータを追加する関数を実装する。<br>
ローカルでのAzureStorage再現はVScode拡張機能のAzuriteを使用する。

## 実装手順

### 事前準備

TimmerTriggerは、スケジュール管理のために、AzureStorageが必要となり、ローカル環境で実行する場合でも代替品を用意する必要がある。

- Azurite
  - 概要
    - Microsoft製の、Azure Storage（Blob/Queue/Table）をローカルPC上で再現するエミュレータ。
    - クラウド契約やコストなしで、Azure Storageに依存する処理をローカル開発中に動作確認できる。
  - 導入方法
    - VScode拡張機能（一番手軽。今回はこれ）
      - <img width="700" height="162" alt="image" src="https://github.com/user-attachments/assets/c15103dc-644c-4605-8194-7dd58b859fb7" />
    - `npx azurite`（Node.jsがあれば一時実行可）
    - Docker（mcr.microsoft.com/azure-storage/azuriteイメージ）

### コーディング


### 起動

1. Azuriteの起動
    - Ctrl + Shift + Pでコマンドパレットを開き、`Azurite:Start`を選択すると起動される