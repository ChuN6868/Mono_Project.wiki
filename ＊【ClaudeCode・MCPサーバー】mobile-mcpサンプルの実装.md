[ClaudeCode目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ClaudeCode%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

- スマホアプリ開発において、Claude Codeからスマホ操作をするための MCP サーバー設定手順
- スマホアプリの結合テストなどを自動化する際に役立つ

## 前提条件

- 未調査

## 実装方法

ルートフォルダ配下に`.mcp.json`を下記のように作成

```json
{
    "mcpServers": {
        "playwr": {
            "command": "npx",
            "args": [
                "@playwright/mcp@latest",
                "--browser",
                "msedge",
                "--viewport-size",
                "1280,720"
            ]
        }
    }
}
```