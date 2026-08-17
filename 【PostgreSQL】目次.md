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
// ローカルの場合
psql -h localhost -U postgres

// ホストなどを指定する場合
psql -h <AzureのPostgresリソース名>.postgres.database.azure.com -p 5432 -U <ログインユーザー> postgres
```

DB一覧
```
\l
```

DB作成
```
CREATE DATABASE demo;
```

接続するDBの変更
```
\c DB名
※接続しているDB名が左側に表示されるようになる
```

接続中のDB内のテーブル一覧表示
```
\dt
```

DBからの切断
```
\q
```

ユーザーの作成
```
CREATE USER <ユーザー名> WITH PASSWORD '<パスワード>';
```

ユーザーに対してDB接続権限の付与
```
GRANT CONNECT ON DATABASE <DB名> TO <ユーザー名>;
```

ユーザーに対してスキーマの使用権限の付与
```
GRANT USAGE ON SCHEMA public TO <ユーザー名>;
```

### マイグレーション用ユーザーの場合

DDL権限（CREATE/ALTER/DROP）が必要。

ユーザーに対してDDL + DML 全権限（マイグレーションに必要）
```
GRANT ALL PRIVILEGES ON SCHEMA public TO <ユーザー名>;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO <ユーザー名>;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO <ユーザー名>;
```

ユーザーに対して今後作成されるテーブルにも自動で権限付与
```
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO <ユーザー名>;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON SEQUENCES TO <ユーザー名>;
```

### WebAppsバックエンド用ユーザーの場合

最小権限の原則に従い、DMLのみ（SELECT/INSERT/UPDATE/DELETE）。

DMLのみ（DDL権限は付与しない）
```
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_user;
```

今後作成されるテーブルにも自動で権限付与
```
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT USAGE, SELECT ON SEQUENCES TO app_user;
```

## 照合順序について

ソート順などを適応する際に、何を基準にソートするか設定する箇所

- 照合順序の基本情報（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90PostgreSQL%E3%83%BB%E7%85%A7%E5%90%88%E9%A0%86%E5%BA%8F%E3%80%91%E5%9F%BA%E6%9C%AC%E6%83%85%E5%A0%B1)）

## SQL

- テーブルのリセット（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90PostgreSQL%E3%83%BBSQL%E3%80%91%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%81%AE%E3%83%AA%E3%82%BB%E3%83%83%E3%83%88)）
  - テーブルデータの全消去とシーケンスのリセット