[Git目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Git%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

- 一般的にプロキシ設定が必要なのは、PCから接続先へ直接通信できない、または会社のネットワーク規則上、プロキシを経由する必要がある場合。
- 設定範囲
  - `git config`の設定範囲は主に以下の4段階で、設定が重複した場合は、より範囲の狭い設定が優先される。
  - 全リポジトリに一括で適用でき、かつ他ユーザーにも影響しないことから、`global`が一般的に採用される。

範囲 | 対象 | 保存先ファイル（Windows） | 設定方法
-- | -- | -- | --
system | PC上の全ユーザー | `C:\Program Files\Git\etc\gitconfig` | `git config --system ...`
global | 現在のユーザーの全リポジトリ | `C:\Users\<ユーザー名>\.gitconfig` | `git config --global ...`
local | 現在のリポジトリだけ | `<リポジトリ>.git\config` | `git config ...`
worktree | 特定の作業ツリー | `<リポジトリ>.git\config.worktree` など | `git config --worktree ...`

## 設定手順

1. `git config --global http.proxy http://255.255.255.255:99999`を実行（255の箇所はIPアドレス、99999の箇所はポート番号に適宜書き換え）
2. `git config --global https.proxy http://255.255.255.255:99999`を実行（255の箇所はIPアドレス、99999の箇所はポート番号に適宜書き換え）

## 確認手順

1. `git config --global --get http.proxy`
2. `git config --global --get https.proxy`

## 削除手順

1. `git config --global --unset http.proxy`
2. `git config --global --unset https.proxy`