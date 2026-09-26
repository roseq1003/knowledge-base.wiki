[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# JOINと副問い合わせの使い分け

## JOINと副問い合わせ

同じ処理をJOINと副問い合わせのどちらでも書ける場合がある。

例えば、

> 注文したことがあるユーザー

を取得する場合。

### JOIN

```sql
SELECT DISTINCT
    u.*
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id;
```

### EXISTS

```sql
SELECT *
FROM users u
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = u.id
);
```

どちらでも目的を達成できる。

ただし、SQLの意味やDBの最適化によって適した方法が異なる。

## JOINを使う場面

JOINは主に、

> 複数テーブルの列を1つの結果に表示したい

場合に向いている。

例えば、

```text
ユーザー名
商品名
注文数
```

を同時に表示したい場合：

```sql
SELECT
    u.name,
    p.name AS product_name,
    o.quantity
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id
INNER JOIN products p
    ON o.product_id = p.id;
```

## 副問い合わせを使う場面

副問い合わせは、

> ある検索結果を条件として別の検索をしたい

場合に理解しやすい。

例えば、

```text
平均より高い
最大値と同じ
あるデータが存在する
別の検索結果に含まれる
```

といった条件で使われる。

例：

```sql
SELECT *
FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);
```

## JOINと副問い合わせの考え方

### JOIN

```text
テーブルA
+
テーブルB
↓
1つの検索結果にする
```

### 副問い合わせ

```text
SQL
↓
結果を作る
↓
その結果を
別のSQLで利用する
```

---

[前：検索結果の登録：INSERT ... SELECT](SQL-Insert-Select) | [目次へ戻る](TableMerge) | [次：結合条件・1対多・NULLの注意点](SQL-Join-Pitfalls)
