[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# 相関副問い合わせ・EXISTS

## 外側の行を参照する副問い合わせ（補足）

```sql
SELECT u.id, u.name
FROM users AS u
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.user_id = u.id
);
```

内側の条件に外側の `u.id` が登場する。ユーザーごとに「対応する注文が存在するか」を判定するため、これは相関副問い合わせでもある。

`EXISTS` は1件でも結果があれば真になる。`SELECT 1` の「1」は注文数ではなく、存在確認用の定数である。注文が複数あっても、この例ではユーザーの行は増えない。

### NOT EXISTS

```sql
SELECT u.id, u.name
FROM users AS u
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.user_id = u.id
);
```

対応する注文のないユーザーを取得する。

### ユーザーごとの注文数

```sql
SELECT u.name,
       (SELECT COUNT(*) FROM orders AS o WHERE o.user_id = u.id) AS order_count
FROM users AS u;
```

注文がなければ件数は0になる。「外側の行ごとに考える」のは意味を理解するための説明で、実際の実行方法はDBの最適化によって変わる。

参考：[PostgreSQLのEXISTS](https://www.postgresql.org/docs/current/functions-subquery.html#FUNCTIONS-SUBQUERY-EXISTS)。



---

[前：副問い合わせの基本・IN・スカラー副問い合わせ](SQL-Subqueries) | [目次へ戻る](TableMerge) | [次：インラインビューの基本](SQL-Inline-Views)
