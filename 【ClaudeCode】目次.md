# 概要

## 購入手順

Proプランを月額で購入するパターンを例にする

1. ClaudeCodeの公式サイトにアクセスする（[リンク](https://claude.com/ja/product/claude-code)）
2. 下にスクロールし、Proプランの「Claudeを試す」をクリックする
    - <img width="350" height="150" alt="image" src="https://github.com/user-attachments/assets/10f7298f-e86b-47a8-99dc-1bf532de3366" />
3. ログイン済みの場合、左下のユーザーアイコンから、「設定」を開く
4. 「請求」タブを開き、「プランをアップグレード」を開く
5. 月間、年間の選択と、プランの選択をする
6. クレカ情報、ユーザー情報、請求先名などを入力し購読する

## 必要な設定

### 入力データが保管されないようにする

社外秘の情報をClaudeCodeに入力した際、そのデータがClaudeCode側に保管され学習データとして使用されないようにする必要がある。

【設定手順】
1. デスクトップアプリを開き、左下のユーザーアイコンから設定を開く
2. プライバシータブを開き、「AIモデルの改善にご協力ください」の項目をOffにする

## MCPサーバー追加手順

### 概要

- 実装方法
  - Postgresサンプル（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ClaudeCode%E3%83%BBMCP%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%80%91Postgres%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85)）
  - DevOpsサンプル（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ClaudeCode%E3%83%BBMCP%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%80%91DevOps%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85)）
  - Playwrightサンプル（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ClaudeCode%E3%83%BBMCP%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%80%91Playwright%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85)）
  - mobile-mcpのサンプル（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ClaudeCode%E3%83%BBMCP%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%80%91mobile-mcp%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85)）
  - Miroの追加（まだ正常に動作したことない）（[リンク]()）

1. PowerShellなどで`npm install -g @anthropic-ai/claude-code`を実行
2. `claude`を実行
3. 内容を見ながら選択して初期の設定をする
4. claudeのターミナル画面で、`claude mcp add --transport http miro https://mcp.miro.com`を実行
5. ルートフォルダに、`.claude/settings.json`を作成。中身は下記の通り

```
{
  "mcpServers": {
    "miro": {
      "type": "http",
      "url": "https://mcp.miro.com/",
      "headers": {
        "X-AI-Source": "claude-code-plugin"
      }
    }
  }
}

```

6. claudeのターミナル画面で`/mcp auth`を実行
7. miroとの認証のフェーズに入るのでボタンポチポチで進めていく

## SKILLsについて

### 概要

多分、人力で作成するより、ClaudeCodeに作成させるのが一番良い

- 実装方法
  - 差分からプルリクコメントを考えるSKILLサンプル（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ClaudeCode%E3%83%BBSKILLs%E3%80%91%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85)）
  - mobile-mcpでdevicekit-androidを使用する際のSKILL（[リンク]()）
- SKILL化するアイデア
  - スキル化させたい内容があった際に、他のスキルと比較し、競合対象が無いかや、一般的にスキル内容として変でないかを確認させる
  - 何かしら問題が発生した際には、その内容をSKILL化するか人間に確認させる。また、その時は上記のスキル競合確認も動かす
    - 書いていて思ったが、これってそれぞれのスキルをサブエージェントとして作成？してうまいこと呼び出すようにできるのかな？
  - 毎回の命令に対し実行され、ClaudeCodeの各作業内容をドキュメントに起こさせて、無駄だった処理を明らかにさせる
    - トークンの消費などに関わってくる
    - よく分かっていないが、フックとも組み合わせる
  - サブエージェントがあったとして、それぞれのエージェントでやっていいことの内容や読み込むべきエリアを限定させたりする
- 理想
  - 作業は全てAIが行い、SKILLでの制御によってAIの中で作業がどんどん回り、人間が実施するのは意思決定のみになること

## ClaudeCodeとGitHubCopilotの違い

<img width="710" height="600" alt="image" src="https://github.com/user-attachments/assets/6a029c73-896e-4778-887d-35869e94112e" />

## サブエージェントについて

- 基本情報
  - 普段直接やり取りしている相手がメインエージェント
  - サブエージェントとは、メインエージェントが特定の機能を別のエージェントに任せる機能のこと
  - サブエージェントの作業結果は人間ではなく、メインエージェントに返され、メインエージェントが判断して人間に返すかサブエージェントに次の仕事を渡すか決める
- サブエージェントのメリット
  - 大量の調査結果やログをメインの会話に持ち込まず、要約だけ受け取れる
  - 毎回同じチェック観点で作業できて、品質を揃えられる
  - 調査担当にはRead・Grepだけ許可し、EditやBashを禁止するなどして、権限を制御しやすい
  - 複数の独立した調査を同時に進められるなど、作業を並列化できる
- 実装方法
  - いつか調査したらまとめる

## スケジューリングについて

クラウド？かバックグラウンド？かで動作する、作業を自動スケジューリングして動作してくれる機能があるらしい。<br>
例として、1日の始めに昨日の受信メールを確認し、返信が必要なメールを洗い出してもらったり。