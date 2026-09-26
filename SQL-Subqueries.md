[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# 副問い合わせの基本・IN・スカラー副問い合わせ

## 副問い合わせとは（補足）

SQLの中に書く別の検索である。条件の値、表示する値、表として使う結果などを求める。

### 1つの値を使う

```sql
SELECT *
FROM users
WHERE age > (SELECT AVG(age) FROM users);
```

全ユーザーの平均年齢より高い行を取得する。1列・1行の結果を値として使うものをスカラー副問い合わせという。0行ならNULLになり、複数行は多くのDBでエラーになるため、1行になる条件や集計を使う。

### INで複数の値を使う

```sql
SELECT *
FROM users
WHERE id IN (SELECT user_id FROM orders);
```

注文に登場するユーザーを取得する。内側の検索は複数行を返してよい。

`NOT IN` の結果にはNULLが影響する。注文のないユーザーを探す場合は、[NOT EXISTSの例](SQL-Correlated-Subqueries)も参照。

### SELECT句で値を表示する

```sql
SELECT name, age, (SELECT AVG(age) FROM users) AS average_age
FROM users;
```

各ユーザーの行に全体の平均年齢を表示する。

参考：[PostgreSQLの副問い合わせ式](https://www.postgresql.org/docs/current/functions-subquery.html)。

## 検索編からの入門例：サブクエリ

SQLの中に別のSQLを書く方法である。

```sql
SELECT *
FROM users
WHERE age > (
    SELECT AVG(age)
    FROM users
);
```

平均年齢より年上のユーザーを取得する。

---

[前：外部結合・クロス結合・自己結合](SQL-Join-Types) | [目次へ戻る](TableMerge) | [次：相関副問い合わせ・EXISTS](SQL-Correlated-Subqueries)
