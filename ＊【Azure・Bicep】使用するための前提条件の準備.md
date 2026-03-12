# Bicepを使用するための準備

## Azure CLIのインストール確認
```cmd
az --version
```

## Bicep CLIのインストール（Azure CLIに統合済み）
```cmd
az bicep version
```
→ Azure CLIをインストール済みなら、az bicepコマンドを初回実行した時点でBicep CLIが自動ダウンロードされる。

## Azure CLIにログイン
```cmd
az login
```
※az loginでCLIでログインをすると、azコマンドで誤って本番環境や別プロジェクトを操作してしまったなどが起きる可能性があることに注意<br>
例えば、ログインしなくても使えるコマンドだけを使用して、必要がある作業だけはGUIでやるなど対応法はさまざまある