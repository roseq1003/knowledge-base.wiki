[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# 表の結合・INNER JOIN・LEFT JOIN

## INNER JOINとLEFT JOIN（補足）

`users` はユーザー、`orders` は注文を表す。`u` と `o` はテーブルの別名である。

### INNER JOIN

条件に一致する組み合わせを取り出す。

```sql
SELECT u.name, o.product
FROM users AS u
INNER JOIN orders AS o ON u.id = o.user_id;
```

下のサンプル表なら、山田のノート・ペン、佐藤のファイルの3行になる。注文のない鈴木は結果に含まれない。

### LEFT JOIN

左側のユーザーを全員残す。対応する注文のないユーザーも表示する。

```sql
SELECT u.name, o.product
FROM users AS u
LEFT JOIN orders AS o ON u.id = o.user_id;
```

上の3行に加え、鈴木の行が表示される。この行の `product` は `NULL` になる。

参考：[PostgreSQLの結合](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN)。

## 表の結合

### 概念

表の結合とは、**複数のテーブルに分かれているデータを、共通する列を使って1つの検索結果として扱うこと**である。

例えば、次の2つのテーブルがあるとする。

### users テーブル

id | name
-- | --
1 | 山田
2 | 佐藤
3 | 鈴木

### orders テーブル（補足）

| id | user_id | product |
| --- | --- | --- |
| 101 | 1 | ノート |
| 102 | 1 | ペン |
| 103 | 2 | ファイル |

`users.id` と `orders.user_id` を対応させると、注文にユーザー名を付けられる。結合の結果は下の例を参照。

## 検索編からの入門例：JOIN

複数テーブルを結合する。

```sql
SELECT
    users.name,
    orders.id
FROM users
JOIN orders
    ON users.id = orders.user_id;
```

### INNER JOIN

両方のテーブルで条件が一致する行だけを取得する。

```sql
SELECT *
FROM users
INNER JOIN orders
    ON users.id = orders.user_id;
```

### LEFT JOIN

左側のテーブルをすべて残す。

```sql
SELECT *
FROM users
LEFT JOIN orders
    ON users.id = orders.user_id;
```

---

[目次へ戻る](TableMerge) | [次：外部結合・クロス結合・自己結合](SQL-Join-Types)
