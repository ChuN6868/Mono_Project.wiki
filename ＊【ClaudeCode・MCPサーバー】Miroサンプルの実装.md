[ClaudeCode目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ClaudeCode%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

まだ、動作した実績がないのでメモ程度に

## 実装手順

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