[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# 外部結合・クロス結合・自己結合

## 結合の種類（補足）

| 結合 | 残す行 |
| --- | --- |
| INNER JOIN | 結合条件を満たす組み合わせ |
| LEFT JOIN | 左側の全行と、一致する右側の行 |
| RIGHT JOIN | 右側の全行と、一致する左側の行 |
| FULL OUTER JOIN | 両側の全行。一致しない側の列はNULL |
| CROSS JOIN | 全行の組み合わせ |

### 外部結合

```sql
SELECT u.name, o.product
FROM users AS u
RIGHT JOIN orders AS o ON u.id = o.user_id;
```

注文側をすべて残す。テーブルの左右を入れ替えた `LEFT JOIN` でも表せる。

```sql
SELECT u.name, o.product
FROM users AS u
FULL OUTER JOIN orders AS o ON u.id = o.user_id;
```

両側に対応のない行も残す。対応する構文はDB製品・バージョンで異なる。

### CROSS JOIN

```sql
SELECT u.name, p.name AS product_name
FROM users AS u
CROSS JOIN products AS p;
```

ユーザーが3件、商品が4件なら12行になる。

### 自己結合

同じテーブルに別名を付け、社員と上司のような関係を取り出す。「SELF JOIN」は考え方の名前で、SQLでは通常のJOINを使う。

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees AS e
LEFT JOIN employees AS m ON e.manager_id = m.id;
```

参考：[PostgreSQLのテーブル式](https://www.postgresql.org/docs/current/queries-table-expressions.html)。



---

[前：表の結合・INNER JOIN・LEFT JOIN](SQL-Join-Basics) | [目次へ戻る](TableMerge) | [次：副問い合わせの基本・IN・スカラー副問い合わせ](SQL-Subqueries)
