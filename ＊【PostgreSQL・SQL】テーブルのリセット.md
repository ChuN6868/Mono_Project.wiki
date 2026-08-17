[PostgreSQL目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90PostgreSQL%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# テーブルのリセット

## データを全削除し、AUTO INCREMENT（シーケンス）をリセット
### シンプルなSQL
```sql
TRUNCATE TABLE テーブル名 RESTART IDENTITY;
```
* TRUNCATE TABLE users
  * → テーブル users の全データを削除（条件を指定しないDELETE文と結果は同じになる）
  * メリット
    * 一行ずつ削除していくDELETE文に比べ、テーブルを一度削除し作成する処理のためデータ量が多い場合は高速
  * デメリット
    * ロールバックができなくなる

* RESTART IDENTITY
  * → 関連する シーケンス（AUTO INCREMENT） をリセット（1から再スタート）

### 外部キー参照先も含めて全削除するSQL
テーブルに外部キー制約がある場合は、参照先にデータが無くてもcascadeが無いとエラーになるらしい
```sql
TRUNCATE TABLE テーブル名 RESTART IDENTITY CASCADE;
```