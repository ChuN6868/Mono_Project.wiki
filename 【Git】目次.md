# 概要

## 環境構築

- git for Windowsのインストール（[リンク](https://gitforwindows.org/)）
  - 設定値は未調査

## Git Config

- 設定範囲
  - `git config`の設定範囲は主に以下の4段階で、設定が重複した場合は、より範囲の狭い設定が優先される。
  - 全リポジトリに一括で適用でき、かつ他ユーザーにも影響しないことから、`global`が一般的に採用される。

範囲 | 対象 | 保存先ファイル（Windows） | 設定方法
-- | -- | -- | --
system | PC上の全ユーザー | `C:\Program Files\Git\etc\gitconfig` | `git config --system ...`
global | 現在のユーザーの全リポジトリ | `C:\Users\<ユーザー名>\.gitconfig` | `git config --global ...`
local | 現在のリポジトリだけ | `<リポジトリ>.git\config` | `git config ...`
worktree | 特定の作業ツリー | `<リポジトリ>.git\config.worktree` など | `git config --worktree ...`

- プロキシ設定（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Git%E3%83%BBGitConfig%E3%80%91%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E8%A8%AD%E5%AE%9A)）
- ユーザー情報（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Git%E3%83%BBGitConfig%E3%80%91%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%83%85%E5%A0%B1)）
  - push時などに使われる認証情報の話も、コミット時に使用されるだけのユーザー名の話も両方書いてある

## 基本的なコマンド

### cloneからpushまでの一連のコマンド

- `git clone https://github.com/xxxx/リポジトリ名.git`
  - cloneしてくるコマンド
  - ちなみに、cloneじゃなくてzipファイルのダウンロードで取得すると`.git`フォルダがついてこないのでgit管理できない
- `git pull origin main`
  - mainブランチで実行するコマンドで、ローカルのmainブランチを最新の状態に更新する
- `git checkout -b feature/#1`
  - 現在のブランチを複製し、新規のブランチを作成するコマンド
  - 既存の別ブランチに移動する場合は、`-b`オプションを付けないで実行する
- `git status`
  - 差分のあったファイルを、コミット状態も混みで一覧表示してくれる
- `git add .`
  - 実行しているフォルダ配下のすべての差分をaddしてくれる
  - ファイル名も指定すればそのファイルだけaddできる
- `git commit -m "my first commit"`
  - addされた差分をcommitできる
  - `-m`のオプションでメッセージを添付でき、基本はメッセージも添付する
- `git push -u origin main`
  - commitされた差分をリモートブランチに反映させる

### 初期の構築段階で使用

- `git init`
  - まだローカルのプロジェクトがgit管理されていない場合に実行し、`.git`ディレクトリを作成してgit管理する
- `git branch -M 変更後ブランチ名`
  - 現在のブランチ名を他の名前に上書きするコマンド
  - `-M`の場合は他に同名のブランチがあってもそれを削除して、現在のブランチ名を強制的に上書きできる
  - `-m`の場合は他に同名のブランチがあった場合は、エラーもしくは確認が表示される
  - よく使われるのは初期の初期でmasterブランチをmainブランチに変更するときである
    - `git branch -M main`
- `git remote add origin https://github.com/xxxx/作成済みのリポジトリ名.git`
  - すでにローカルにあるプロジェクトを新規でremoteリポジトリにつなぎたい場合に使用
  - まだローカルのプロジェクトがgit管理されていない場合は、`git init`で`.git`ディレクトリを先に作成する必要がある
- `git remote set-url origin https://github.com/xxxx/別のリポジトリ名.git`
  - remoteブランチのURLを既存の別のremoteブランチに変えたい場合に使用

## コミット

- 特定のコミットまで戻る方法（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Git%E3%83%BB%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%80%91%E7%89%B9%E5%AE%9A%E3%81%AE%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%81%BE%E3%81%A7%E6%88%BB%E3%82%8B)）
- 空フォルダをgit管理させる方法
  - `.gitkeep`という名前でファイルを置いておくのがコミュニティの慣習となっている

## GitWorkTree

- 基本（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Git%E3%83%BBGitWorkTree%E3%80%91%E5%9F%BA%E6%9C%AC)）