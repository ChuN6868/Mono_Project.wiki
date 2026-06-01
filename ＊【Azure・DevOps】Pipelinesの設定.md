[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

下記のステップが必要

- DevOpsとAzurePortal側のテナントと接続する
  - DevOpsのService Connectionで設定する
- Pipelineを記述し、トリガーや対象フォルダなどを設定する

※今回の手順では下記2つが前提条件となる
- AzurePortal側でサブスクリプションを持っていること
- DevOpsで操作するユーザーがAzurePortal側のテナントの内部ユーザーであり、かつ「アプリの登録」ができる権限を付与されていること
  - EntraID > 管理 > ロールと管理者、から見れる画面で、「アプリケーション開発者」以上の権限があればよい

## Service Connectionの設定

1. Project Settings > Pipelines > Service connections > Create service connection を選択
2. 「Azure Resource Manager」を選択してNextをクリック
3. 下記のように項目を選択して登録する
    - Identity type, Credential, Scope levelは添付画像の通り
    - サブスクリプションは自分のものを選択
    - リソースグループは対象のものを選択
    - Service Connection Nameは好みで入力
    - Securityは「Grant access permission to all pipelines」にチェックを入れる
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/294d5ce7-650c-4730-9826-8d2908549f03" />

4. EntraID > 管理 > アプリの登録、を選択して作成したものが表示されていることを確認する

## Pipeline側の設定

1. 生成AIなどを用いてpipeline用のymlファイルを作成する（例：frontend/pipelines/frontend-cicd-dev.yml）
    - mainブランチへマージまでしておく
2. Pipelines > Pipelines > Create Pipeline、をクリック
3. パイプラインの設定
    - Connect
      - Azure Repos Gitを選択
    - Select
      - 該当するプロジェクトを選択
    - Configure
      - Existing Azure Pipelines YAML file、を選択
      - mainブランチから対象のymlファイルを選択する
    - Review
      - Variables、をクリック
      - New variable、クリック
      - 下記のように変数を設定

変数名 | 値
-- | --
AZURE_SERVICE_CONNECTION | サービス接続名（例: azure-connection）
FRONTEND_WEBAPP_NAME | Web App 名（例: demo-frontend）
BACKEND_WEBAPP_NAME | Web App 名（例: demo-backend）
RESOURCE_GROUP_NAME | リソースグループ名（例: demo-rg）

4. パイプラインを実行する
    - 管理者の承認が求められるが、2回目以降は求められないので初回だけ承認する