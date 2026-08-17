[SpringBoot目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Spring-boot%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# MyBatis一括更新の説明

## 今回の解説の対象となるSQL文
```xml
<update id="updateHoge" parameterType="int">
    UPDATE
        hoge AS target
    SET
        hoge_mng_id = source.hoge_mng_id
        , hoge_number = source.hoge_number
        , hoge_content = source.hoge_content
        , update_datetime = CURRENT_TIMESTAMP
    FROM (
        VALUES
    <foreach collection="postUpdateHogeList" item="updateItem" separator="," >
        (
            #{updateItem.hogeId},
            #{updateItem.hogeMngId},
            #{updateItem.hogeNumber},
            #{updateItem.hogeContent}
        )
    </foreach>
    ) AS source(
        hoge_id,
        hoge_mng_id,
        hoge_number,
        hoge_content
    )
        WHERE target.hoge_id = source.hoge_id 
</update>
```

このコードは**PostgreSQLの一括更新（Bulk Update）**を実行するMyBatis XMLマッパーです。分かりやすく説明します。

## 全体の流れ

このSQLは「複数のhogeデータを一度に更新する」処理を行います。

## 具体例で理解する

### 入力データ（postUpdateHogeList）

```java
List<PostUpdateHogeModel> postUpdateHogeList = [
    { hogeId: 1, hogeMngId: 20, hogeNumber: 3, hogeContent: "更新後の内容1" },
    { hogeId: 2, hogeMngId: 20, hogeNumber: 4, hogeContent: "更新後の内容2" },
    { hogeId: 5, hogeMngId: 20, hogeNumber: 7, hogeContent: "更新後の内容3" }
]
```

### 生成されるSQL

```sql
UPDATE hoge AS target
SET
    hoge_mng_id = source.hoge_mng_id,
    hoge_number = source.hoge_number,
    hoge_content = source.hoge_content
FROM (
    VALUES
        (1, 20, 3, '更新後の内容1'),
        (2, 20, 4, '更新後の内容2'),
        (5, 20, 7, '更新後の内容3')
) AS source(
    hoge_id,
    hoge_mng_id,
    hoge_number,
    hoge_content
)
WHERE target.hoge_id = source.hoge_id;
```

## コードの各部分の説明

### 1. `<update id="updateHoge" parameterType="int">`

- **id**: Javaから呼び出すメソッド名（`updateHoge`）
- **parameterType**: 戻り値の型（更新件数のint）

### 2. `UPDATE hoge AS target`

- **hoge**: 更新対象のテーブル名
- **AS target**: このテーブルに「target」という別名をつける

### 3. `SET` 句

```sql
SET
    hoge_mng_id = source.hoge_mng_id,
    hoge_number = source.hoge_number,
    hoge_content = source.hoge_content
```

更新する列を指定。`source`（後述の一時テーブル）から値を取得して設定します。

### 4. `FROM (VALUES ...) AS source(...)`

これがこのSQLの**核心部分**です。

```sql
FROM (
    VALUES
        (1, 20, 3, '更新後の内容1'),
        (2, 20, 4, '更新後の内容2'),
        (5, 20, 7, '更新後の内容3')
) AS source(hoge_id, hoge_mng_id, hoge_number, hoge_content)
```

**動作:**
1. `VALUES`句で**一時的なテーブル**を作成
2. この一時テーブルに`source`という別名をつける
3. 各列に名前を付ける: `hoge_id`, `hoge_mng_id`, `hoge_number`, `hoge_content`

**イメージ:**

| hoge_id | hoge_mng_id | hoge_number | hoge_content |
|---------|-------------|-------------|--------------|
| 1 | 20 | 3 | 更新後の内容1 |
| 2 | 20 | 4 | 更新後の内容2 |
| 5 | 20 | 7 | 更新後の内容3 |

### 5. `<foreach>` タグ

```xml
<foreach collection="postUpdateHogeList" item="updateItem" separator="," >
    (
        #{updateItem.hogeId},
        #{updateItem.hogeMngId},
        #{updateItem.hogeNumber},
        #{updateItem.hogeContent}
    )
</foreach>
```

**動作:**
- `postUpdateHogeList`の各要素をループ
- 各要素を`updateItem`という変数名で参照
- `,`（カンマ）で各行を区切る

**生成結果:**
```sql
(1, 20, 3, '更新後の内容1'),
(2, 20, 4, '更新後の内容2'),
(5, 20, 7, '更新後の内容3')
```

### 6. `WHERE target.hoge_id = source.hoge_id`

- **target**: 更新対象の`hoge`テーブル
- **source**: VALUES句で作成した一時テーブル
- **条件**: `hoge_id`が一致する行だけを更新

## 実行の流れ（図解）

```
┌─────────────────────────────────────┐
│ 既存のhogeテーブル (target)           │
├─────────────┬───────────────┬────────┤
│ hoge_id    │ hoge_number   │ content│
├─────────────┼───────────────┼────────┤
│    1       │      1        │ 古い内容1 │  ← IDが1の行を更新
│    2       │      2        │ 古い内容2 │  ← IDが2の行を更新
│    3       │      5        │ 古い内容3 │
│    5       │      6        │ 古い内容5 │  ← IDが5の行を更新
└─────────────┴───────────────┴────────┘
                    ↑
              WHERE句でマッチング
                    ↓
┌─────────────────────────────────────┐
│ 一時テーブル (source)                 │
├─────────────┬───────────────┬────────┤
│ hoge_id    │ hoge_number   │ content│
├─────────────┼───────────────┼────────┤
│    1       │      3        │ 更新後1  │
│    2       │      4        │ 更新後2  │
│    5       │      7        │ 更新後3  │
└─────────────┴───────────────┴────────┘

              ↓ 更新実行

┌─────────────────────────────────────┐
│ 更新後のhogeテーブル                  │
├─────────────┬───────────────┬────────┤
│ hoge_id    │ hoge_number   │ content│
├─────────────┼───────────────┼────────┤
│    1       │      3        │ 更新後1  │ ✅ 更新された
│    2       │      4        │ 更新後2  │ ✅ 更新された
│    3       │      5        │ 古い内容3 │ （変更なし）
│    5       │      7        │ 更新後3  │ ✅ 更新された
└─────────────┴───────────────┴────────┘
```

## なぜこの方法を使うのか？

### ❌ 悪い方法（1件ずつ更新）

```java
for (PostUpdateHogeModel item : postUpdateHogeList) {
    hogeMapper.updateHoge(item); // 3回DBアクセス
}
```

**問題点:**
- データベースへのアクセスが3回発生
- ネットワーク往復が3回
- パフォーマンスが悪い

### ✅ 良い方法（一括更新）

```java
hogeMapper.updateHoge(postUpdateHogeList); // 1回のDBアクセス
```

**メリット:**
- データベースへのアクセスが1回
- ネットワーク往復が1回
- **高速で効率的**

## まとめ

| 要素 | 説明 |
|------|------|
| **目的** | 複数のhogeデータを一度に更新 |
| **方法** | PostgreSQLの`VALUES`句で一時テーブルを作成し、`UPDATE ... FROM`で一括更新 |
| **利点** | 1回のSQL実行で複数行を更新できるため高速 |
| **キーポイント** | `<foreach>`でJavaのListをSQLの`VALUES`句に変換 |

このパターンは**大量データの一括更新**に非常に有効で、PostgreSQLの強力な機能を活用した実装です。

## XMLマッパーの完全なコード例

```xml
<!-- hogeを一括更新 -->
<update id="updateHoge" parameterType="int">
    UPDATE
        hoge AS target
    SET
        hoge_mng_id = source.hoge_mng_id
        , hoge_number = source.hoge_number
        , hoge_content = source.hoge_content
    FROM (
        VALUES
    <foreach collection="postUpdateHogeList" item="updateItem" separator="," >
        (
            #{updateItem.hogeId},
            #{updateItem.hogeMngId},
            #{updateItem.hogeNumber},
            #{updateItem.hogeContent}
        )
    </foreach>
    ) AS source(
        hoge_id,
        hoge_mng_id,
        hoge_number,
        hoge_content
    )
        WHERE target.hoge_id = source.hoge_id
</update>
```

## Javaインターフェース定義

```java
/**
 * 更新データに紐づくhogeデータを更新
 */
int updateHoge(@Param("postUpdateHogeList") List<PostUpdateHogeModel> postUpdateHogeList);
```