[ClaudeCode目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ClaudeCode%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

- スマホアプリ開発において、Claude Codeからスマホ操作をするための MCP サーバー設定手順
- スマホアプリの結合テストなどを自動化する際に役立つ
- Androidエミュレーター全般に言えるが、日本語入力に対応していないため、別途「ADBKeyBoard」をエミュレーターにインストールする必要がある（実機も同様）

## 前提条件

- Node.js v20以上
- Android Platform Tools(adb)
- (iOSの場合)Xcode Command Line Tools

## 実装方法

ルートフォルダ配下に`.mcp.json`を下記のように作成

```json
{
  "mcpServers": {
    "mobile-mcp": {
      "command": "npx",
      "args": ["-y", "@mobilenext/mobile-mcp@latest"]
    }
  }
}
```