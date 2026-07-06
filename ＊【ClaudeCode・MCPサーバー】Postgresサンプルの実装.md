[ClaudeCode目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ClaudeCode%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

このMCPはPostgresの読み取りのみ可能なもので書き込みは不可。書き込みが可能なものは別途存在する。

## 実装方法

1. ルートフォルダ配下に`.mcp.json`を作成
    - `postgresql://<ユーザー名>:<パスワード>@localhost:5432/<DB名>`で記述する
    - 一部を環境変数にしたい場合は、`${}`で囲んで、Windows環境変数などに登録する
```
{
  "mcpServers": {
        "postgres": {
            "command": "npx",
            "args": [
                "-y",
                "@modelcontextprotocol/server-postgres",
                "postgresql://postgres:${DEMO_DB_PASSWORD}@localhost:5432/demo"
            ]
        }
  }
}
```

2. 環境変数を設定した場合は、Windowsの環境変数で、変数と値を登録する
3. VScodeを再起動し、`postgresのMCPサーバーを使用できるか、疎通テストをして。`と命令して動作するか確認する。