[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# インラインビューの基本

## 検索結果を表として使う（補足）

`FROM` 句の副問い合わせは、検索結果を一時的な表のように扱う。インラインビュー、派生表などと呼ばれる。

```sql
SELECT summary.prefecture, summary.user_count
FROM (
    SELECT prefecture, COUNT(*) AS user_count
    FROM users
    GROUP BY prefecture
) AS summary
WHERE summary.user_count >= 10;
```

内側で都道府県ごとの人数を集計し、外側で10人以上の都道府県を選ぶ。`summary` は検索結果に付けた別名であり、保存されたテーブルを新しく作っているわけではない。

処理を段階ごとに読むと、複雑なSQLも理解しやすくなる。同じ目的を `HAVING COUNT(*) >= 10` で書ける場合もある。

注文の集計を使った具体的な読み方は、[インラインビューの実践例](InlineView)を参照。

参考：[PostgreSQLのFROM句の副問い合わせ](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-SUBQUERIES)。



---

[前：相関副問い合わせ・EXISTS](SQL-Correlated-Subqueries) | [目次へ戻る](TableMerge) | [次：インラインビューの実践例](InlineView)
