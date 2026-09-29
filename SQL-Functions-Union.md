[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# UNION：検索結果をまとめる

## 特徴と基本形

UNIONは2つの検索結果を縦にまとめる集合演算子である。列を横に結合するJOINとは役割が異なる。

```sql
SELECT 列 FROM 表A
UNION
SELECT 列 FROM 表B;
```

| 演算子 | 重複の扱い |
| --- | --- |
| UNION | 同じ結果行を1行にまとめる |
| UNION ALL | 重複した結果行もすべて残す |

## サンプルデータ

集合演算の3ページでは、次の2つの表を使う。

| customers_a.customer_id | customers_b.customer_id |
| --- | --- |
| 1 | 2 |
| 2 | 3 |
| 2 | —（行なし） |

Aは3行、Bは2行である。「—」はNULL値ではない。

## SQL例と結果

```sql
SELECT customer_id FROM customers_a
UNION
SELECT customer_id FROM customers_b
ORDER BY customer_id;
-- 1, 2, 3
```

UNIONをUNION ALLに変えると `1, 2, 2, 2, 3` の5行になる。明細を欠かさずまとめたい場合はUNION ALL、同一行を取り除きたい場合はUNIONを使う。

## 注意点

左右のSELECTは列数をそろえ、同じ位置の列を対応可能なデータ型にする。列名で自動的に対応するわけではない。複数列を指定した場合、重複判定は選択した列全体で行われる。

並び順は最後のORDER BYで指定する。UNIONだけではソート順は保証されない。この例はOracle 19c・MySQL 8.4・PostgreSQL・SQL Serverで使える基本形である。

参考：[Oracle：集合演算子](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/The-UNION-ALL-INTERSECT-MINUS-Operators.html)。

---

[前：HAVING句：集計結果の絞り込み](SQL-Functions-Having) | [④の目次へ戻る](SQL-Functions) | [次：MINUS：一方にだけ存在する行を取り出す](SQL-Functions-Minus)
