[ClaudeCode目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ClaudeCode%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

Claude Code から Azure DevOps に接続するための MCP サーバー設定手順です。<br>
プロジェクト情報（ワークアイテム、リポジトリ、ビルド等）を Claude Code 上から参照できるようになります。

## 前提条件

- Node.js 18 以上がインストールされていること
- Azure DevOps の Personal Access Token (PAT) を発行済みであること

## 手順

### 1. Personal Access Token (PAT) の発行

PAT が未発行の場合、以下の手順で発行してください。

1. Azure DevOps にアクセス
2. ユーザーと歯車のアイコンをクリックし、「Personal Access Tokens」を選択
![image.png](https://dev.azure.com/PGINNOV8/c7615536-5561-4179-9bd8-2243350b78f2/_apis/git/repositories/11e24314-d151-40a6-b427-40032da75642/pullRequests/729/attachments/image.png) 

3. **New Token** をクリック
4. 下記のように設定

- Name: 適当な文字列
- Scopes: カスタム
  - Work Items: Read
  - Code: Read
![image (2).png](https://dev.azure.com/PGINNOV8/c7615536-5561-4179-9bd8-2243350b78f2/_apis/git/repositories/11e24314-d151-40a6-b427-40032da75642/pullRequests/729/attachments/image%20%282%29.png) 

5. 「Create」をクリック
6. トークンが生成されるので、表示されるトークンをコピーしておく

  
### 2. 環境変数の設定

**PAT は `.mcp.json` に直接記載しないでください（セキュリティ上の理由）。**

PowerShell を開き、以下のコマンドで Windows のユーザー環境変数に PAT を設定します。

```powershell
[System.Environment]::SetEnvironmentVariable('AZURE_DEVOPS_PAT', '自分のPATをここに貼り付け', 'User')
```

設定確認:

```powershell
[System.Environment]::GetEnvironmentVariable('AZURE_DEVOPS_PAT', 'User')
```

> **注意**: 環境変数の反映には、VSCode（Claude Code）の再起動が必要です。

### 3. 動作確認

1. PC を再起動する
2. Claude Code を新しいセッションで起動する
3. 以下のように依頼して接続を確認する

```
Azure DevOps のmcpサーバーを利用して接続できるか確認して
```

`test_connection` で `"success": true` が返れば設定完了です。


## 設定ファイル

プロジェクトの `.mcp.json` に以下の設定が含まれています（PAT は環境変数から読み込まれます）。

```json
{
    "azure-devops": {
        "command": "npx",
        "args": [
            "-y",
            "azure-devops-mcp"
        ],
        "env": {
            "AZURE_DEVOPS_URL": "https://dev.azure.com",
            "AZURE_DEVOPS_COLLECTION": "<DevOpsの組織名>",
            "AZURE_DEVOPS_PROJECT": "<DevOpsのプロジェクト名>",
            "AZURE_DEVOPS_PAT": "${AZURE_DEVOPS_PAT}"
        }
    }
}
```

| 環境変数 | 値 | 説明 |
|---|---|---|
| `AZURE_DEVOPS_URL` | `https://dev.azure.com` | Azure DevOps のベース URL |
| `AZURE_DEVOPS_COLLECTION` | `Hogehoge` | 組織名 |
| `AZURE_DEVOPS_PROJECT` | `hogedemo` | デフォルトプロジェクト名 |
| `AZURE_DEVOPS_PAT` | (環境変数で設定) | 各自の PAT |

## トラブルシューティング


| 症状 | 原因 | 対処 |
|---|---|---|
| `AZURE_DEVOPS_PAT is required` | 環境変数が未設定または未反映 | 手順2を実施し、VSCode を再起動 |
| `Failed to find api location` | URL 設定が不正 | `.mcp.json` の `AZURE_DEVOPS_URL` と `AZURE_DEVOPS_COLLECTION` を確認 |
| `401 Unauthorized` | PAT の期限切れまたは権限不足 | Azure DevOps で PAT を再発行（手順1参照） |
| MCP ツールが表示されない | サーバー起動失敗 | `npx -y azure-devops-mcp` を手動実行してエラーを確認 |