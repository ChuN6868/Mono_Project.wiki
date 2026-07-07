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

1. 生成AIなどを用いてpipeline用のymlファイルを作成する（例：frontend/pipelines/frontend-cicd-dev.yml、[参考](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BBDevOps%E3%80%91Pipelines%E3%81%AE%E8%A8%AD%E5%AE%9A#%E5%8F%82%E8%80%83yaml%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)）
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

### 参考YAMLファイル

#### frontend用のyml

```yml
# ============================================================
# Frontend (Angular) → Azure Web Apps デプロイパイプライン
#
# 技術スタック準拠バージョン:
#   Node.js    : v22.x  (LTS / 運用実績重視)
#   Angular CLI: v20.3.26
#
# 事前準備:
#   1. Azure DevOps の Project Settings > Service connections で
#      Azure Resource Manager の接続を作成し、その名前を
#      AZURE_SERVICE_CONNECTION に設定する
#   2. 以下のパイプライン変数を設定する
#      - AZURE_SERVICE_CONNECTION : サービス接続名
#      - FRONTEND_WEBAPP_NAME     : デプロイ先の Web App 名
#      - RESOURCE_GROUP_NAME      : Web App が属するリソースグループ名
#   3. デプロイ先 Web App のランタイムは Node.js (Linux) を推奨
#      ※ アプリケーション設定に以下を追加する
#         WEBSITE_NODE_DEFAULT_VERSION : ~22
#         SCM_DO_BUILD_DURING_DEPLOYMENT: false
# ============================================================

trigger:
  branches:
    include:
      - main
  paths:
    include:
      - frontend/**

pr: none

variables:
  ARTIFACT_NAME: frontend-drop
  BUILD_OUTPUT_DIR: frontend/dist/frontend/browser

pool:
  vmImage: ubuntu-latest

stages:
  # ----------------------------------------------------------
  # ステージ1: ビルド
  # ----------------------------------------------------------
  - stage: Build
    displayName: Build (Angular)
    jobs:
      - job: BuildJob
        displayName: ng build --configuration production
        steps:
          - script: |
              curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
              sudo apt-get install -y nodejs
              node --version
              npm --version
            displayName: Node.js 22.x をインストール (NodeSource)

          - script: npm install
            displayName: npm install
            workingDirectory: frontend

          - script: npm run build
            displayName: Angular プロダクションビルド
            workingDirectory: frontend

          # Angular の出力先: dist/frontend/browser/
          # ※ angular.json で outputPath を変更している場合は
          #   BUILD_OUTPUT_DIR 変数を合わせて修正すること
          - task: ArchiveFiles@2
            displayName: ビルド成果物を ZIP 圧縮
            inputs:
              rootFolderOrFile: $(BUILD_OUTPUT_DIR)
              includeRootFolder: false
              archiveType: zip
              archiveFile: $(Build.ArtifactStagingDirectory)/frontend.zip
              replaceExistingArchive: true

          - task: PublishBuildArtifacts@1
            displayName: ビルド成果物を発行
            inputs:
              PathtoPublish: $(Build.ArtifactStagingDirectory)
              ArtifactName: $(ARTIFACT_NAME)
              publishLocation: Container

  # ----------------------------------------------------------
  # ステージ2: デプロイ
  # ----------------------------------------------------------
  - stage: Deploy
    displayName: Deploy to Azure Web Apps
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployJob
        displayName: Deploy Angular static files
        environment: production-frontend
        strategy:
          runOnce:
            deploy:
              steps:
                - task: DownloadBuildArtifacts@1
                  displayName: 成果物をダウンロード
                  inputs:
                    buildType: current
                    artifactName: $(ARTIFACT_NAME)
                    downloadPath: $(Pipeline.Workspace)

                - task: AzureWebApp@1
                  displayName: Azure Web Apps へデプロイ
                  inputs:
                    azureSubscription: $(AZURE_SERVICE_CONNECTION)
                    appType: webAppLinux
                    appName: $(FRONTEND_WEBAPP_NAME)
                    resourceGroupName: $(RESOURCE_GROUP_NAME)
                    package: $(Pipeline.Workspace)/$(ARTIFACT_NAME)/frontend.zip
                    runtimeStack: NODE|22-lts
                    startUpCommand: 'npx serve -s /home/site/wwwroot -l 8080'
```

#### backend用のymlファイル（JAR）

```yml
# ============================================================
# Backend (Spring Boot) → Azure Web Apps デプロイパイプライン
#
# 技術スタック準拠バージョン:
#   OpenJDK    : v21  (LTS / 運用実績重視)
#   Maven      : v3.9.x (最新版 後方互換性強)
#   Spring Boot: v3.5.14
#
# 事前準備:
#   1. Azure DevOps の Project Settings > Service connections で
#      Azure Resource Manager の接続を作成し、その名前を
#      AZURE_SERVICE_CONNECTION に設定する
#   2. 以下のパイプライン変数を設定する
#      - AZURE_SERVICE_CONNECTION : サービス接続名
#      - BACKEND_WEBAPP_NAME      : デプロイ先の Web App 名
#      - RESOURCE_GROUP_NAME      : Web App が属するリソースグループ名
# ============================================================

trigger:
  branches:
    include:
      - main
  paths:
    include:
      - backend/**

pr: none

variables:
  JAVA_VERSION: '21'
  MAVEN_CACHE_FOLDER: $(Pipeline.Workspace)/.m2/repository
  ARTIFACT_NAME: backend-drop

pool:
  vmImage: ubuntu-latest

stages:
  # ----------------------------------------------------------
  # ステージ1: ビルド
  # ----------------------------------------------------------
  - stage: Build
    displayName: Build (Maven)
    jobs:
      - job: BuildJob
        displayName: Maven package
        steps:
          - task: JavaToolInstaller@0
            displayName: Java $(JAVA_VERSION) をセットアップ
            inputs:
              versionSpec: $(JAVA_VERSION)
              jdkArchitectureOption: x64
              jdkSourceOption: PreInstalled

          - task: Cache@2
            displayName: Maven キャッシュを復元
            inputs:
              key: 'maven | "$(Agent.OS)" | backend/pom.xml'
              restoreKeys: |
                maven | "$(Agent.OS)"
                maven
              path: $(MAVEN_CACHE_FOLDER)

          - task: Maven@4
            displayName: mvn clean package
            inputs:
              mavenPomFile: backend/pom.xml
              goals: clean package
              options: >
                -DskipTests
                -Dmaven.repo.local=$(MAVEN_CACHE_FOLDER)
              publishJUnitResults: false

          - task: CopyFiles@2
            displayName: JAR ファイルをステージングへコピー
            inputs:
              SourceFolder: backend/target
              Contents: '*.jar'
              TargetFolder: $(Build.ArtifactStagingDirectory)

          - task: PublishBuildArtifacts@1
            displayName: ビルド成果物を発行
            inputs:
              PathtoPublish: $(Build.ArtifactStagingDirectory)
              ArtifactName: $(ARTIFACT_NAME)
              publishLocation: Container

  # ----------------------------------------------------------
  # ステージ2: デプロイ
  # ----------------------------------------------------------
  - stage: Deploy
    displayName: Deploy to Azure Web Apps
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployJob
        displayName: Deploy JAR
        environment: production-backend
        strategy:
          runOnce:
            deploy:
              steps:
                - task: DownloadBuildArtifacts@1
                  displayName: 成果物をダウンロード
                  inputs:
                    buildType: current
                    artifactName: $(ARTIFACT_NAME)
                    downloadPath: $(Pipeline.Workspace)

                - script: |
                    mv $(Pipeline.Workspace)/$(ARTIFACT_NAME)/*.jar \
                       $(Pipeline.Workspace)/$(ARTIFACT_NAME)/ROOT.jar
                  displayName: JAR を ROOT.jar にリネーム

                - task: AzureWebApp@1
                  displayName: Azure Web Apps へデプロイ
                  inputs:
                    azureSubscription: $(AZURE_SERVICE_CONNECTION)
                    appType: webAppLinux
                    appName: $(BACKEND_WEBAPP_NAME)
                    resourceGroupName: $(RESOURCE_GROUP_NAME)
                    package: $(Pipeline.Workspace)/$(ARTIFACT_NAME)/ROOT.jar
```

#### backend用のymlファイル（WAR）

WARのファイル名は、ROOT.warである必要がある。

```yml
# ============================================================
# Backend (Spring Boot) → Azure Web Apps デプロイパイプライン
#
# 技術スタック準拠バージョン:
#   OpenJDK    : v21  (LTS / 運用実績重視)
#   Maven      : v3.9.x (最新版 後方互換性強)
#   Spring Boot: v3.5.14
#
# 事前準備:
#   1. Azure DevOps の Project Settings > Service connections で
#      Azure Resource Manager の接続を作成し、その名前を
#      AZURE_SERVICE_CONNECTION に設定する
#   2. 以下のパイプライン変数を設定する
#      - AZURE_SERVICE_CONNECTION : サービス接続名
#      - BACKEND_WEBAPP_NAME      : デプロイ先の Web App 名
#      - RESOURCE_GROUP_NAME      : Web App が属するリソースグループ名
# ============================================================

trigger:
  branches:
    include:
      - main
  paths:
    include:
      - backend/**

pr: none

variables:
  JAVA_VERSION: '21'
  MAVEN_CACHE_FOLDER: $(Pipeline.Workspace)/.m2/repository
  ARTIFACT_NAME: backend-drop

pool:
  vmImage: ubuntu-latest

stages:
  # ----------------------------------------------------------
  # ステージ1: ビルド
  # ----------------------------------------------------------
  - stage: Build
    displayName: Build (Maven)
    jobs:
      - job: BuildJob
        displayName: Maven package
        steps:
          - task: JavaToolInstaller@0
            displayName: Java $(JAVA_VERSION) をセットアップ
            inputs:
              versionSpec: $(JAVA_VERSION)
              jdkArchitectureOption: x64
              jdkSourceOption: PreInstalled

          - task: Cache@2
            displayName: Maven キャッシュを復元
            inputs:
              key: 'maven | "$(Agent.OS)" | backend/pom.xml'
              restoreKeys: |
                maven | "$(Agent.OS)"
                maven
              path: $(MAVEN_CACHE_FOLDER)

          - task: Maven@4
            displayName: mvn clean package
            inputs:
              mavenPomFile: backend/pom.xml
              goals: clean package
              options: >
                -DskipTests
                -Dmaven.repo.local=$(MAVEN_CACHE_FOLDER)
              publishJUnitResults: false

          - task: CopyFiles@2
            displayName: WAR ファイルをステージングへコピー
            inputs:
              SourceFolder: backend/target
              Contents: '*.war'
              TargetFolder: $(Build.ArtifactStagingDirectory)

          - task: PublishBuildArtifacts@1
            displayName: ビルド成果物を発行
            inputs:
              PathtoPublish: $(Build.ArtifactStagingDirectory)
              ArtifactName: $(ARTIFACT_NAME)
              publishLocation: Container

  # ----------------------------------------------------------
  # ステージ2: デプロイ
  # ----------------------------------------------------------
  - stage: Deploy
    displayName: Deploy to Azure Web Apps
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployJob
        displayName: Deploy WAR
        environment: production-backend
        strategy:
          runOnce:
            deploy:
              steps:
                - task: DownloadBuildArtifacts@1
                  displayName: 成果物をダウンロード
                  inputs:
                    buildType: current
                    artifactName: $(ARTIFACT_NAME)
                    downloadPath: $(Pipeline.Workspace)

                - script: |
                    mv $(Pipeline.Workspace)/$(ARTIFACT_NAME)/*.war \
                       $(Pipeline.Workspace)/$(ARTIFACT_NAME)/ROOT.war
                  displayName: WAR を ROOT.war にリネーム

                - task: AzureWebApp@1
                  displayName: Azure Web Apps へデプロイ
                  inputs:
                    azureSubscription: $(AZURE_SERVICE_CONNECTION)
                    appType: webAppLinux
                    appName: $(BACKEND_WEBAPP_NAME)
                    resourceGroupName: $(RESOURCE_GROUP_NAME)
                    package: $(Pipeline.Workspace)/$(ARTIFACT_NAME)/ROOT.war
                    runtimeStack: TOMCAT|10.1-java21
```

#### AzureFunctions用のymlファイル

```yml
# ============================================================
# Azure Functions (Java) → Azure Functions デプロイパイプライン
#
# 技術スタック準拠バージョン:
#   OpenJDK                     : v21  (LTS / 運用実績重視)
#   Maven                       : v3.9.x (最新版 後方互換性強)
#   Azure Functions Maven Plugin: v1.36.0
#
# 事前準備:
#   1. Azure DevOps の Project Settings > Service connections で
#      Azure Resource Manager の接続を作成し、その名前を
#      AZURE_SERVICE_CONNECTION に設定する
#   2. 以下のパイプライン変数を設定する
#      - AZURE_SERVICE_CONNECTION : サービス接続名
#      - FUNCTION_APP_NAME        : デプロイ先の Function App 名
#      - RESOURCE_GROUP_NAME      : Function App が属するリソースグループ名
#
# 補足:
#   1. Build と Deploy を1つの deployment job にまとめると、Cache@2 タスクが
#      "Unable to find pipeline caching scopes" で失敗する既知の不具合がある
#      (https://github.com/microsoft/azure-pipelines-tasks/issues/11869)。
#      そのため backend パイプラインと同様に Build(通常job) / Deploy(deployment job)
#      の2ステージに分割している。
#   2. デプロイ先の Function App が Flex Consumption プラン（Linux専用）のため、
#      デプロイには AzureFunctionApp@2 ではなく AzureCLI@2 +
#      `az functionapp deployment source config-zip` を使用している。
#      - AzureFunctionApp@2 (isFlexConsumption: true) は、実際にはコンテンツを
#        反映せず接続確認だけで成功扱いになる既知の不具合がある
#        (https://github.com/microsoft/azure-pipelines-tasks/issues/21032,
#         https://github.com/microsoft/azure-pipelines-tasks/issues/21051)
#      - `az functionapp deploy --type zip` は Flex Consumption では
#        「Status Code: 415」で失敗する。Flex Consumption 向けにMicrosoft公式が
#        案内しているのは `az functionapp deployment source config-zip` のため、
#        そちらを使用すること。
#        (https://learn.microsoft.com/azure/azure-functions/flex-consumption-how-to)
#      Flex Consumption でない場合は、通常の AzureFunctionApp@2
#      (appType: functionApp) に戻して問題ない。
#   3. デプロイ前に `WEBSITE_RUN_FROM_PACKAGE` アプリ設定を削除している。
#      この設定はFlex ConsumptionのSKUではサポートされておらず、残っていると
#      "InvalidAppSettingsException" でZIPデプロイが失敗する。
#      （初回のHelloWorldデプロイ時にVS Code拡張/Core Toolsなどが自動付与した
#      ものと推測される。手動でPortalから削除しても良いが、再発防止のため
#      毎回のデプロイ前に削除するステップとして組み込んでいる）
# ============================================================

trigger:
  branches:
    include:
      - main
  paths:
    include:
      - functions/**

pr: none

variables:
  JAVA_VERSION: '21'
  MAVEN_CACHE_FOLDER: $(Pipeline.Workspace)/.m2/repository
  ARTIFACT_NAME: functions-drop

pool:
  vmImage: ubuntu-latest

stages:
  # ----------------------------------------------------------
  # ステージ1: ビルド
  # ----------------------------------------------------------
  - stage: Build
    displayName: Build (Maven)
    jobs:
      - job: BuildJob
        displayName: Maven package
        steps:
          - task: JavaToolInstaller@0
            displayName: Java $(JAVA_VERSION) をセットアップ
            inputs:
              versionSpec: $(JAVA_VERSION)
              jdkArchitectureOption: x64
              jdkSourceOption: PreInstalled

          - task: Cache@2
            displayName: Maven キャッシュを復元
            inputs:
              key: 'maven | "$(Agent.OS)" | functions/pom.xml'
              restoreKeys: |
                maven | "$(Agent.OS)"
                maven
              path: $(MAVEN_CACHE_FOLDER)

          - task: Maven@4
            displayName: mvn clean package (azure-functions:package)
            inputs:
              mavenPomFile: functions/pom.xml
              goals: clean package
              options: >
                -DskipTests
                -Dmaven.repo.local=$(MAVEN_CACHE_FOLDER)
                -DfunctionAppName=$(FUNCTION_APP_NAME)
                -DfunctionResourceGroup=$(RESOURCE_GROUP_NAME)
              publishJUnitResults: false

          - task: ArchiveFiles@2
            displayName: デプロイ用ZIPを作成
            inputs:
              rootFolderOrFile: functions/target/azure-functions/$(FUNCTION_APP_NAME)
              includeRootFolder: false
              archiveType: zip
              archiveFile: $(Build.ArtifactStagingDirectory)/functions.zip

          - task: PublishBuildArtifacts@1
            displayName: ビルド成果物を発行
            inputs:
              PathtoPublish: $(Build.ArtifactStagingDirectory)
              ArtifactName: $(ARTIFACT_NAME)
              publishLocation: Container

  # ----------------------------------------------------------
  # ステージ2: デプロイ
  # ----------------------------------------------------------
  - stage: Deploy
    displayName: Deploy to Azure Functions
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployJob
        displayName: Deploy ZIP
        environment: production-functions
        strategy:
          runOnce:
            deploy:
              steps:
                - task: DownloadBuildArtifacts@1
                  displayName: 成果物をダウンロード
                  inputs:
                    buildType: current
                    artifactName: $(ARTIFACT_NAME)
                    downloadPath: $(Pipeline.Workspace)

                - task: AzureCLI@2
                  displayName: Flex Consumption非対応の WEBSITE_RUN_FROM_PACKAGE を削除
                  inputs:
                    azureSubscription: $(AZURE_SERVICE_CONNECTION)
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      az functionapp config appsettings delete \
                        --resource-group $(RESOURCE_GROUP_NAME) \
                        --name $(FUNCTION_APP_NAME) \
                        --setting-names WEBSITE_RUN_FROM_PACKAGE || true

                - task: AzureCLI@2
                  displayName: Azure Functions へデプロイ (az functionapp deployment source config-zip)
                  inputs:
                    azureSubscription: $(AZURE_SERVICE_CONNECTION)
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      echo "=== az cli version (upgrade前) ==="
                      az version

                      # config-zipがFlex ConsumptionでWEBSITE_RUN_FROM_PACKAGEを誤って
                      # 要求する既知のリグレッションがCLIの特定バージョンで報告されているため、
                      # デプロイ前に最新版へ上げて切り分ける
                      az upgrade --yes --only-show-errors || echo "az upgrade に失敗しましたが処理を続行します"

                      echo "=== az cli version (upgrade後) ==="
                      az version

                      az functionapp deployment source config-zip \
                        --resource-group $(RESOURCE_GROUP_NAME) \
                        --name $(FUNCTION_APP_NAME) \
                        --src $(Pipeline.Workspace)/$(ARTIFACT_NAME)/functions.zip
```