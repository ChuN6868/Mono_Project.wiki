# SQL実行計画の取得

## SQL実行計画とは
いつか埋める

## 取得方法
取得したいSQLの全文として、`EXPLAIN ANALYZE`を挿入して実行するだけ。
```sql
EXPLAIN ANALYZE 
SELECT
    hm.hoge_mng_id AS hogeMngId
    , hm.update_datetime AS updateDatetime 
FROM
    hoge_mng hm 
WHERE
    hm.fiscal_year = '2026' 
    AND hm.hoge_cd = '10';
```