[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# 結合と副問い合わせのまとめ

## 結合のまとめ

```text
INNER JOIN
↓
両方に存在するもの

LEFT JOIN
↓
左側は全部残す

RIGHT JOIN
↓
右側は全部残す

FULL OUTER JOIN
↓
左右両方を全部残す

SELF JOIN
↓
同じテーブル同士を結合
```

## 副問い合わせのまとめ

```text
副問い合わせ
↓
SQLの中にSELECTを書く

WHEREの副問い合わせ
↓
検索条件に使う

SELECTの副問い合わせ
↓
表示する値を求める

FROMの副問い合わせ
↓
インラインビュー

相関副問い合わせ
↓
外側の行を参照する

INSERT ... SELECT
↓
SELECT結果を登録する
```

## 最低限覚えておきたいSQL

### INNER JOIN

```sql
SELECT
    u.name,
    o.product
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id;
```

### LEFT JOIN

```sql
SELECT
    u.name,
    o.product
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id;
```

### 自己結合

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.id;
```

### 通常の副問い合わせ

```sql
SELECT *
FROM users
WHERE age > (
    SELECT AVG(age)
    FROM users
);
```

### 相関副問い合わせ

```sql
SELECT *
FROM users u
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = u.id
);
```

### インラインビュー

```sql
SELECT *
FROM (
    SELECT
        prefecture,
        COUNT(*) AS user_count
    FROM users
    GROUP BY prefecture
) AS summary
WHERE user_count >= 10;
```

### 副問い合わせを利用したINSERT

```sql
INSERT INTO adult_users (
    user_id,
    name
)
SELECT
    id,
    name
FROM users
WHERE age >= 20;
```

## 全体のイメージ

表の結合は、

```text
複数のテーブル
↓
関連する列でつなぐ
↓
1つの検索結果として扱う
```

仕組みである。

副問い合わせは、

```text
あるSELECTを実行
↓
その結果を
↓
別のSQLで利用する
```

仕組みである。

JOINと副問い合わせを理解すると、複数テーブルを扱うSQLや複雑な検索条件をかなり柔軟に書けるようになる。

---

[前：結合条件・1対多・NULLの注意点](SQL-Join-Pitfalls) | [目次へ戻る](TableMerge)
