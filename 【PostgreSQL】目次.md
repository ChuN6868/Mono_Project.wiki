# 概要

## 環境構築

1. 公式サイト（[リンク](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)）からバージョンを選び、インストーラーをダウンロードする
2. ガイドに従ってボタンポチポチで設定を進める
3. インストールが完了すると、スタックビルドを入れるか選択する画面になる
    - pgAdminを入れるかどうかなので、A5SQLなど他のGUIツールがあるなら不要
4. 不要なのでチェックを外して完了する
5. 環境変数を設定してPATHを通す
    - PATHを編集し、`C:\Program Files\PostgreSQL\17\bin`と入力してOKで閉じる
    - 17の箇所はバージョンに合わせる
    - 複数バージョンがある場合は、一番上に配置したものが反映される
6. `psql --version`を実行して、インストールしたバージョンが表示されることを確認

## コマンド

バージョン確認
```
psql --version
```

ログイン
```
psql -U postgres
```

DB一覧
```
\l
```

DB作成
```
CREATE DATABASE demo;
```

【Prisma環境構築】
mkdir db
cd db
npm init -y

npm install prisma --save-dev
npm install @prisma/client
npm install typescript ts-node @types/node --save-dev

npx prisma init --datasource-provider postgresql

schema.prismaファイルにUserテーブルの定義を記述

npx prisma migrate dev --name init 
⇒マイグレーションファイルが作成される。
⇒テーブルが作成される。

npx prisma generate

npx prisma db seed


※prismaには2種類のアプローチがある
１．schema.prisma起点
２．DDL起点