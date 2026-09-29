[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# MINUS：一方にだけ存在する行を取り出す

## 特徴と使い方（Oracle 19c）

MINUSは左の検索結果から、右にも存在する行を除いた結果を返す集合演算子である。差集合と呼ぶ。結果の重複も取り除く。

```sql
SELECT 列 FROM 表A
MINUS
SELECT 列 FROM 表B;
```

## SQL例と結果

[UNIONのサンプル](SQL-Functions-Union)では、Aに1・2・2、Bに2・3がある。

```sql
SELECT customer_id FROM customers_a
MINUS
SELECT customer_id FROM customers_b
ORDER BY customer_id;
-- 1
```

上下を入れ替えた「B MINUS A」の結果は3である。差集合は順序によって意味が変わる。会員一覧から購入者一覧を除いて未購入者を調べる、といった用途に使える。

## 注意点・DBによる違い

左右で列数をそろえ、同じ位置の列の型を対応させる。複数列を選ぶと行全体を比較するため、IDだけの差を求めたい場合はIDだけを選ぶ。

PostgreSQL・SQL Server・MySQL 8.4では、この用途に `EXCEPT` を使う。

```sql
SELECT customer_id FROM customers_a
EXCEPT
SELECT customer_id FROM customers_b;
```

MySQLの古いバージョンではEXCEPTを利用できない場合がある。対象DBとバージョンを確認する。MINUSは数値の引き算 `-` とは別の構文である。

参考：[Oracle：集合演算子](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/The-UNION-ALL-INTERSECT-MINUS-Operators.html)、[MySQL：EXCEPT](https://dev.mysql.com/doc/refman/8.4/en/except.html)。

---

[前：UNION：検索結果をまとめる](SQL-Functions-Union) | [④の目次へ戻る](SQL-Functions) | [次：INTERSECT：両方に共通する行を取り出す](SQL-Functions-Intersect)
