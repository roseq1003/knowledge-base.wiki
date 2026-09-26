[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# 結合条件・1対多・NULLの注意点

## JOINで注意する点

JOINでは結合条件が非常に重要である。

例えば、

```sql
SELECT *
FROM users
JOIN orders;
```

のように適切な条件なしで結合すると、非常に多くの組み合わせが生成される場合がある。

通常は、

```text
ON users.id = orders.user_id
```

のような結合条件を指定する。

## 1対多の結合

JOINでは、1つの行が複数行になることがある。

例えば、

```text
山田

注文1
注文2
注文3
```

の場合、

```sql
SELECT
    u.name,
    o.product
FROM users u
JOIN orders o
    ON u.id = o.user_id;
```

結果は、

```text
山田 注文1
山田 注文2
山田 注文3
```

となる。

JOINしたから重複したのではなく、

> 山田に対応する注文が3件存在する

ため3行になっている。

## JOINとNULL

外部結合では、対応データが存在しない部分に `NULL` が入る。

```sql
SELECT
    u.name,
    o.product
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id;
```

注文がない場合：

```text
鈴木 | NULL
```

となる。

この性質を利用して、

```text
WHERE o.id IS NULL
```

とすると、

> 対応するデータが存在しないもの

を検索できる。

---

[前：JOINと副問い合わせの使い分け](SQL-Join-Selection) | [目次へ戻る](TableMerge) | [次：結合と副問い合わせのまとめ](SQL-Join-Summary)
