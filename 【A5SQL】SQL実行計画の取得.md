[A5SQL目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90A5SQL%E3%80%91%E7%9B%AE%E6%AC%A1)

# SQL実行計画の取得

## SQL実行計画とは
いつか埋める

## 取得方法
取得したいSQLの全文として、`EXPLAIN ANALYZE`を挿入して実行するだけ。<br>
※もしxmsファイルで変数(`#{fiscalYear}`)を使っている場合は適当な値に置換する。<br>
※ANALYZEの場合実際に実行されてしまうので、DELETEやUPDATEなど実行前後で値を変えたくない場合は補足に記載したようにロールバックも記述すること。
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

### 補足（ロールバック）
下記のように、`BEGIN;`と`ROLLBACK;`を**必ず**記述すること。
```sql
BEGIN;

EXPLAIN ANALYZE
DELETE
FROM
    hoge_mng
WHERE
    hoge_mng_id IN (4, 5, 6);

ROLLBACK;  -- 変更を取り消す
```

## 結果の解析
1. 「データエクスポート」というアイコンがあるのでそれをクリックし、CSVなどでエクスポートする。
2. 下の2行に「Planning Time」と「Execution Time」が記載されているので確認。
    * Planning Time（計画時間）
      * PostgreSQLがSQLクエリをどのように実行するか決定する時間
      * インデックスの使用可否、結合順序、アクセスパスなどを決定
      * 統計情報を参照してコストベースの最適化を行う
    * Execution TIme（実行時間）
      * 実際にクエリを実行してデータを取得・処理する時間
      * ディスクI/O、メモリアクセス、CPU処理などの実時間
3. 上記の計画時間と実行時間を合算した「合計時間」を算出する。
    * この値が10ms以下であれば、ユーザーが待ち時間を感じない優秀なSQLと評価できる（AI曰く）