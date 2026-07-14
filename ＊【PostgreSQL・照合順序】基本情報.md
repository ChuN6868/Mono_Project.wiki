[PostgreSQL目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90PostgreSQL%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

ソート順などを適応する際に、何を基準にソートするか設定する箇所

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