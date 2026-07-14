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

- 照合順序の基本情報（[リンク]()）

AzurePortalでの確認手順
1. AzurePortalのPostgresリソース > 設定 > データベース > 追加
    - <img width="437" height="268" alt="image" src="https://github.com/user-attachments/assets/de8b9222-96ed-4b26-9889-5b9d82768ca4" />

- 基本情報
  - 照合順序はサーバー作成時に決めるのではなく、データベース作成時に設定する
  - サーバー作成時にデフォルトで作成されるpostgresDBはen_US.utf8で固定
  - それ以降の自作するデータベースはCREATE DATABASEコマンドのオプションで設定可能

```sql
CREATE DATABASE mydb
  ENCODING='UTF8'
  LC_COLLATE='ja_JP.utf-8'
  LC_CTYPE='ja_JP.utf-8'
  TEMPLATE='template0';
```