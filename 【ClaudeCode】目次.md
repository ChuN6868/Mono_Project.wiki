# 概要

## 購入手順

Proプランを月額で購入するパターンを例にする

1. ClaudeCodeの公式サイトにアクセスする（[リンク](https://claude.com/ja/product/claude-code)）
2. 下にスクロールし、Proプランの「Claudeを試す」をクリックする
    - <img width="350" height="150" alt="image" src="https://github.com/user-attachments/assets/10f7298f-e86b-47a8-99dc-1bf532de3366" />
3. a

## 必要な設定

### 入力データが保管されないようにする

社外秘の情報をClaudeCodeに入力した際、そのデータがClaudeCode側に保管され学習データとして使用されないようにする必要がある。

【設定手順】
1. hoge
2. hoge

## MCPサーバー追加手順

- Miroの追加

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



- 実装方法
  - サンプル（[リンク]()）

## ClaudeCodeとGitHubCopilotの違い

<img width="710" height="600" alt="image" src="https://github.com/user-attachments/assets/6a029c73-896e-4778-887d-35869e94112e" />

