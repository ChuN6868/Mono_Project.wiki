[Git目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Git%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

- ここで言うユーザー名やEmailなどの情報は、認証情報とは別で、コミット時に作成者として登録されるものである

## 設定手順

1. `git config --global http.proxy http://255.255.255.255:99999`を実行（255の箇所はIPアドレス、99999の箇所はポート番号に適宜書き換え）
2. `git config --global https.proxy http://255.255.255.255:99999`を実行（255の箇所はIPアドレス、99999の箇所はポート番号に適宜書き換え）

## 確認手順

1. `git config --global --get http.proxy`
2. `git config --global --get https.proxy`

## 削除手順

1. `git config --global --unset http.proxy`
2. `git config --global --unset https.proxy`