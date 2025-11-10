# テーブルのリセット

## データを全削除し、AUTO INCREMENT（シーケンス）をリセット
### シンプルなSQL
```sql
TRUNCATE TABLE テーブル名 RESTART IDENTITY;
```
* TRUNCATE TABLE users
  * → テーブル users の全データを削除（高速）

* RESTART IDENTITY
  * → 関連する シーケンス（AUTO INCREMENT） をリセット（1から再スタート）

### 外部キー参照先も含めて全削除するSQL
```sql
TRUNCATE TABLE テーブル名 RESTART IDENTITY CASCADE;
```