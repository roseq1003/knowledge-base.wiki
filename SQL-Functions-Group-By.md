[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# GROUP BY句：グループごとの集計

## 特徴と使い方

GROUP BYは同じ値を持つ行をグループに分ける句である。関数ではない。SUM・AVG・COUNTなどの集計関数と組み合わせて、「カテゴリ別」「担当者別」などの集計を行う。

基本形は `SELECT 分類列, 集計関数 FROM 表 GROUP BY 分類列` である。キーワードは `GROUP BY` と2語で記述する。

## SQL例と結果

[SUM・AVG・COUNT](SQL-Functions-Aggregates)のsales表を使う。

```sql
SELECT category,
       SUM(amount) AS total_amount,
       AVG(amount) AS average_amount,
       COUNT(*) AS row_count
FROM sales
GROUP BY category
ORDER BY category;
```

| category | total_amount | average_amount | row_count |
| --- | --- | --- | --- |
| 文具 | 300 | 150 | 2 |
| 書籍 | 300 | 300 | 2 |

表示順は照合順序によって異なる。書籍のAVGはNULLを除いて計算するため300である。

## 複数列で分類する

```sql
-- salesにshop_id（店舗ID）もある場合
SELECT shop_id, category, SUM(amount) AS total_amount
FROM sales
GROUP BY shop_id, category
ORDER BY shop_id, category;
```

この場合は「店舗とカテゴリの組み合わせ」ごとに1行になる。

## 注意点

基本として、SELECTに書く通常の列はGROUP BYにも指定する。たとえばcategoryだけで分類しているのに、集計していないamountをそのまま表示すると、どの行の値を使うのか決まらない。DB固有の例外に頼らず、分類列と集計値を明確にする。

GROUP BY自体は表示順を保証しない。並び順はORDER BYで指定する。分類列がNULLの行は、同じNULLのグループにまとめられる。

参考：[PostgreSQL：GROUP BYとHAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)。

---

[前：SUM・AVG・COUNT：合計・平均・件数](SQL-Functions-Aggregates) | [④の目次へ戻る](SQL-Functions) | [次：HAVING句：集計結果の絞り込み](SQL-Functions-Having)
