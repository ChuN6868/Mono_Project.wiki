# 概要

## GitHubからのデプロイ

1. WebApps→「デプロイ」→「デプロイセンター」を選択
2. ソースをGithubに選択
3. 組織、リポジトリ、ブランチを選択
4. 認証の設定は「基本認証」を選択
5. 画面左上の「保存」を選択
6. github上のmainブランチに「/.github/workflow」にymlファイルが生成される
7. `git pull`を実行して、ローカルのブランチに上記のファイルを反映させる
8. 下記の修正を加える
    - google認証の際のコミット（[リンク](https://github.com/ChuN6868/Mono_Project/commit/46a8c4a95803c15b398511b6d1c067b0727e3bff)）
    - EntraID認証の際のコミット（[リンク](https://github.com/ChuN6868/Mono_Project/commit/144507eb387ca93362651d0085629b19badf9f54)）

修正箇所 | 変更内容
-- | --
paths | FE-Angular/** の変更時のみワークフロー実行
working-directory | ./FE-Angular でビルド実行
path（artifact） | ビルド成果物 dist/fe-angular/browser のみアップロード

