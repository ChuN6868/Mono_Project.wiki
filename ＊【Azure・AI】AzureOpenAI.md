[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

OpenAIのGPT系モデル（文章生成・対話・要約・画像理解など）を、Azureのセキュリティ・認証・リージョン管理の枠組みでAPI経由で使えるようにする

## 基本情報

- コスト
  - 従量課金制であり、リソースを一切使用しなければ0円

## リソース作成手順

1. OpenAIで検索し、「Azure OpenAI」を選択
<img width="319" height="150" alt="image" src="https://github.com/user-attachments/assets/72bdd8cf-b253-4bdf-9676-f7bf86e87a84" />

2. 「作成」ボタンを押下すると、Foundryを使用するかしないかの選択肢が表示される
    - 今回は使用しない
3. 基本情報タブの入力
    - 価格プランは「Standard S0」しかない
4. ネットワークタブの入力
    - パブリックアクセス、VNet経由、アクセス不可から選択する
5. タグタブの入力
    - 名前：Environment、値：Production
    - 名前：Project、値：Poc
    - 名前：Owner、値：Hogehoge@gmail.com
    - このように必要に応じて入力しておくとよい

## モデルデプロイ手順

Azure OpenAIを使用するには、リソース作成後にモデル（例：gpt-4oなど）のデプロイが必要

1. 概要タブの画面から、「Foundryポータルに移動」を選択
<img width="197" height="32" alt="image" src="https://github.com/user-attachments/assets/0b9b7082-9896-488f-a090-f947a94b18e3" />

2. ヘッダーの「新しいFoundry」をOffにする
<img width="185" height="41" alt="image" src="https://github.com/user-attachments/assets/1dfcb20d-57ad-4548-8f53-18dcb9fd7c60" />

