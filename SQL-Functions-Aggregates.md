[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# SUM・AVG・COUNT：合計・平均・件数

## 特徴と基本形

集計関数は複数行から1つの集計値を求める。GROUP BYがなければ対象全体、あればグループごとに計算する。

| 式 | 意味 | NULLの扱い |
| --- | --- | --- |
| SUM(amount) | 合計 | 除外する |
| AVG(amount) | 平均 | 分母・分子から除外する |
| COUNT(*) | 行数 | NULLを含む行も数える |
| COUNT(amount) | 値がある行数 | NULLを除外する |
| COUNT(DISTINCT amount) | 異なる値の数 | NULLと重複を除外する |

## サンプルデータ

以降の集計例では、次の `sales` 表を使う。amountは小数を扱えるDECIMAL型などを想定する。

| id | category | amount |
| --- | --- | --- |
| 1 | 文具 | 100 |
| 2 | 文具 | 200 |
| 3 | 書籍 | 300 |
| 4 | 書籍 | NULL |

## SQL例と結果

```sql
SELECT SUM(amount) AS total_amount,
       AVG(amount) AS average_amount,
       COUNT(*) AS row_count,
       COUNT(amount) AS amount_count,
       COUNT(DISTINCT amount) AS distinct_count
FROM sales;
```

| total_amount | average_amount | row_count | amount_count | distinct_count |
| --- | --- | --- | --- | --- |
| 600 | 200 | 4 | 3 | 3 |

平均は600÷3で200である。NULLを0として計算する `AVG(COALESCE(amount, 0))` なら600÷4で150になる。

## 注意点

対象が0行の場合、GROUP BYなしではCOUNTは0、SUMとAVGはNULLを返す。合計を0として表示したい場合は `COALESCE(SUM(amount), 0)` とする。GROUP BYありで対象行がなければ、グループ自体がなく結果は0行になる。

AVGの戻り値の型はDBと入力型に依存する。SQL Serverで整数列の平均の小数部を必要とする場合などは、`AVG(CAST(amount AS DECIMAL(12, 2)))` と明示する。

参考：[MySQL：集計関数](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)、[Microsoft：AVG](https://learn.microsoft.com/en-us/sql/t-sql/functions/avg-transact-sql)。

---

[前：NVL：NULLを別の値に置き換える](SQL-Functions-Null) | [④の目次へ戻る](SQL-Functions) | [次：GROUP BY句：グループごとの集計](SQL-Functions-Group-By)
