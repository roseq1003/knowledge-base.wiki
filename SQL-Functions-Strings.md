[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# CONCAT・SUBSTRING：文字列の連結と切り出し

## 特徴と使い方

`CONCAT` は文字列をつなげ、`SUBSTRING` は文字列の一部を取り出す。氏名の表示や、商品コードの一部を取り出すときに使う。

| 関数 | 基本形（MySQL 8.4） | 意味 |
| --- | --- | --- |
| CONCAT | `CONCAT(文字列1, 文字列2, ...)` | 引数の順につなげる |
| SUBSTRING | `SUBSTRING(文字列, 開始位置, 文字数)` | 指定位置から指定文字数を取り出す |

## SQL例と結果（MySQL 8.4）

```sql
SELECT CONCAT('山田', ' ', '太郎') AS full_name;
-- 山田 太郎

SELECT SUBSTRING('ABCDE', 2, 3) AS part;
-- BCD
```

開始位置は1から数える。第3引数は終了位置ではなく「取り出す文字数」である。

## 注意点・DBによる違い

MySQLでは `CONCAT('A', NULL)` は `NULL` になる。欠損値を空文字として扱いたい場合は `CONCAT('A', COALESCE(NULL, ''))` とする。

Oracle 19cでは切り出しに `SUBSTR('ABCDE', 2, 3)` を使う。`CONCAT` の引数は2個であり、3個以上の連結には `||` も使える。NULLの連結規則もMySQLとは異なるため、DBを切り替える場合は確認する。

参考：[MySQL：文字列関数](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html)、[Oracle：CONCAT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CONCAT.html)、[Oracle：SUBSTR](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SUBSTR.html)。

---

[④の目次へ戻る](SQL-Functions) | [次：ROUND・TRUNC・MOD：数値の丸めと余り](SQL-Functions-Numbers)
