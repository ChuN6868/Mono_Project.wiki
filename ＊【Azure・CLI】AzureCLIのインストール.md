[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

## 手順
1. 下記サイトからMSIをダウンロードする。<br>
https://learn.microsoft.com/ja-jp/cli/azure/install-azure-cli-windows?view=azure-cli-latest&pivots=msi

2. 確認（）
```cmd
az --version
```

3. ログイン/ログアウト
```cmd
// ログインコマンド
// ログイン後、サブスクリプション一覧が出るので入力してEnter
az login

// ログアウトコマンド
az logout
```

4. Azure Container Instance OIDの取得方法
```cmd
Entra IDのかなり強い権限が無いと取得不可っぽい
```