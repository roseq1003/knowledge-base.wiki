[SQL概要](SQLOverview) › [② データの操作](DataOperation)

# UPDATE：データの更新

## UPDATE

### 役割

`UPDATE` は、すでに存在するデータを**更新する**ための命令である。

基本形は次のとおりである。

```sql
UPDATE テーブル名
SET 列名 = 値
WHERE 条件;
```

例えば、IDが1のユーザーの年齢を26歳に変更する場合は次のように書く。

```sql
UPDATE users
SET age = 26
WHERE id = 1;
```

## 複数の列をUPDATEする

複数の列を同時に変更することもできる。

```sql
UPDATE users
SET
    age = 26,
    prefecture = '神奈川県'
WHERE id = 1;
```

この場合、

- `age`
- `prefecture`

の2つを同時に変更している。

## UPDATEとWHEREの注意

`UPDATE` では `WHERE` が非常に重要である。

例えば次のSQLを書く。

```sql
UPDATE users
SET age = 30;
```

この場合、`WHERE` がないため、

> usersテーブルのすべての行のageが30になる

可能性がある。

そのため、更新前には次のように `SELECT` で対象を確認することが重要である。

```sql
SELECT *
FROM users
WHERE id = 1;
```

対象が正しいことを確認してから、

```sql
UPDATE users
SET age = 26
WHERE id = 1;
```

を実行すると安全である。

## 検索編からの入門例：UPDATE

データを更新する。

```sql
UPDATE users
SET age = 26
WHERE id = 1;
```

`WHERE` を忘れると大量のデータを書き換える可能性があるため、注意が必要である。

---

[前：INSERT：データの追加](SQL-Insert) | [目次へ戻る](DataOperation) | [次：DELETE：データの削除](SQL-Delete)
