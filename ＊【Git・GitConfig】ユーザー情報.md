[Git目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Git%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

- `git push`する際、ローカルのgitアカウントが適切でないと下記のエラーが発生する。
```
remote: Permission to <リモートのユーザー名>/<リモートのリポジトリ名>.git denied to <ローカルのユーザー名>
```

- ここでは、認証などで使用されるローカルGitアカウントと、コミットで使用されるユーザー情報を明確に分けて記述してある
  - ローカルGitアカウント
    - pushなどの時の認証として使われる
  - ユーザー情報
    - git configで設定する、コミットの時に登録される作成者情報（ユーザー名やE-mail）

## ローカルgitアカウントの変更方法

1. Windowsの検索バーから「資格情報マネージャー」で検索
1. 「Windows資格情報」を選択
1. 汎用資格情報の中にある、「`git:https://github.com`」のパネルを探して開く
1. <ローカルのユーザー名>の情報があるはずなので「削除」する
1. 再度`git push`を行うと認証を求められるので正しいアカウントでログインをする

### 資格情報マネージャーで変更してもエラーが解消されない場合

下記手順にて、ターミナル上から直接削除する

1. 現在保存されている資格情報を確認
```
cmdkey /list | findstr github
```
2. 表示されたターゲット名で指定して削除する
```
cmdkey /delete:git:https://<ローカルのユーザー名>@github.com
```
3. 再度`git push`を行い、正しいアカウントでログインする


## 注意点（git configで表示されるユーザー情報）

下記コマンドで表示されるユーザー名やメールは認証とは全く関係ない  
※これはコミットの際に付与される名前とメールの文字列である
```
git config user.name
git config user.email
```

### リポジトリ毎にgitユーザー情報を設定する方法

```
--global なしで設定すれば、そのリポジトリだけ別の名前・メールにできます。


# このリポジトリだけ別の設定
git config user.name "別の名前"
git config user.email "another@example.com"

# PC全体のデフォルト
git config --global user.name "デフォルト名"
git config --global user.email "default@example.com"
ローカル設定（--global なし）が優先されるので、プロジェクトごとに使い分けが可能です。
```
