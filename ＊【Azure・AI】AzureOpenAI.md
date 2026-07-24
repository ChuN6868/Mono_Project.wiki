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

3. 作成したリソースが表示されているのでクリックする
4. 左メニューから、共有リソース > デプロイ、を選択する
5. モデルのデプロイ > 基本モデルをデプロイする、を選択する
<img width="524" height="200" alt="image" src="https://github.com/user-attachments/assets/330dc6bc-4413-4d99-affa-4d9fe7f75dd6" />

6. モデルを選択して、確認ボタンを押下
    - 単なるAzureOpenAIリソースだけでは、ClaudeCode系のモデルは選択できない
      - Foundryプラットフォーム経由でのみ選択できるらしい
    - モデルの種類によって当然、数十倍～数百倍の単価差がある
      - GPT-5-nanoが最安
7. デプロイ設定の入力
    - デプロイ名
      - ここで付けた名前が、後でコードから呼び出す際の識別子となる
    - デプロイの種類
      - グローバル標準
        - プロンプトと応答は、そのモデルがデプロイされているAzureの任意のリージョンで処理されます。地理的な制限はなく、Azureのグローバルインフラで空いているデータセンターに動的にトラフィックをルーティングするため、初期スループット上限が最も高く、モデルの提供範囲も最も広いです。ほとんどのワークロードの起点として一般的に選ばれます。ただし、継続的に高負荷な利用ではレイテンシのばらつきが大きくなることがあります。
      - データゾーン標準
        - 処理は米国・EU・APACのいずれか、指定したデータゾーン内に限定されます（例: EUゾーンならEUデータ境界内のリージョンのみ）。地理ベースのデプロイより高いデフォルトクォータを持ちつつ、データを特定ゾーン内に留めたい場合に使います。コンプライアンス要件（GDPR等）でデータの処理場所を限定したいケースに向いています。

## プレイグラウンドでの動作確認

1. Foundryポータルにデプロイしたモデルが表示されるのでクリック
    - <img width="532" height="243" alt="image" src="https://github.com/user-attachments/assets/fb24f45f-c96b-47a6-9e44-e80108fe10b8" />
2. 「プレイグラウンドで開く」をクリック
3. チャット欄で会話する

## バックエンドアプリ（SpringBoot）からのアクセス

FEからアクセスすることはセキュリティの都合上ほぼない

1. `pom.xml`に下記を追加（propertiesに1行追加、dependencyManagementを新規作成、dependenciesに一つ追加）

```xml
	<properties>
		<java.version>17</java.version>
		<spring-ai.version>1.0.0</spring-ai.version> ←今回追加分
	</properties>
	<dependencyManagement> ←今回追加分
		<dependencies>
			<dependency>
				<groupId>org.springframework.ai</groupId>
				<artifactId>spring-ai-bom</artifactId>
				<version>${spring-ai.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>
	<dependencies>
		<dependency> ←今回追加分
			<groupId>org.springframework.ai</groupId>
			<artifactId>spring-ai-starter-model-azure-openai</artifactId>
		</dependency>
		<その他dependency>
                        ~~~
		<その他/dependency>
	</dependencies>
```

2. `application.properties`に下記を追加

```properties
# Azure OpenAI（キー・エンドポイント・デプロイ名は環境変数から読み込む。直接書かないこと）
spring.ai.azure.openai.api-key=${AZURE_OPENAI_API_KEY}
spring.ai.azure.openai.endpoint=${AZURE_OPENAI_ENDPOINT}
spring.ai.azure.openai.chat.options.deployment-name=${AZURE_OPENAI_DEPLOYMENT_NAME}
# gpt-5-nano等の一部モデルはtemperatureのデフォルト値(1)以外を受け付けないため明示指定
spring.ai.azure.openai.chat.options.temperature=1.0
```

3. ControllerおよびServiceファイルを作成

- controller.java

```java
package com.chun.backend_spring.feature.openai;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OpenAiController {

    private final OpenAiService openAiService;

    public OpenAiController(OpenAiService openAiService) {
        this.openAiService = openAiService;
    }

    @GetMapping("/api/ask")
    public String ask(@RequestParam String question) {
        return openAiService.ask(question);
    }
}
```

- service.java

```java
package com.chun.backend_spring.feature.openai;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class OpenAiService {

    private final ChatClient chatClient;

    public OpenAiService(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    public String ask(String question) {
        return chatClient.prompt()
                .user(question)
                .call()
                .content();
    }
}
```

4. 環境変数に下記３つを追加

- AZURE_OPENAI_API_KEY
- AZURE_OPENAI_ENDPOINT
  - この箇所は、`https://<リソース名>.openai.azure.com/`までで登録すること
  - コピペするともう少し長いがそれは無視すること
- AZURE_OPENAI_DEPLOYMENT_NAME

<img width="856" height="513" alt="image" src="https://github.com/user-attachments/assets/5727b629-4a08-4eba-b5d6-acf4999cd4d6" />
