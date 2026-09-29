[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# HAVING句：集計結果の絞り込み

## 特徴

HAVINGは集計したグループを条件で絞る句である。

| 句 | 絞り込む対象 | 使用例 |
| --- | --- | --- |
| WHERE | 集計する前の各行 | amount >= 200 |
| HAVING | 集計後の各グループ | SUM(amount) >= 300 |

## SQL例と結果

[SUM・AVG・COUNT](SQL-Functions-Aggregates)のsales表を使う。

```sql
SELECT category, SUM(amount) AS total_amount
FROM sales
WHERE amount >= 200
GROUP BY category
HAVING SUM(amount) >= 300
ORDER BY category;
```

| category | total_amount |
| --- | --- |
| 書籍 | 300 |

WHEREで文具100と書籍NULLの行が対象外になる。残った行を分類すると文具200、書籍300となり、HAVINGで合計300以上の書籍だけが残る。

## 件数の条件にも使える

```sql
SELECT category, COUNT(*) AS row_count
FROM sales
GROUP BY category
HAVING COUNT(*) >= 2;
```

この例では文具と書籍がともに2行なので、両方が残る。

## 書く順番と考える順番

SQLは `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY` の順に書く。意味を考えるときは `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY` の順に追うと理解しやすい。実際の実行計画の順序とは区別する。

同じSELECTの集計結果をWHEREで判定する `WHERE SUM(amount) >= 300` とは書かない。HAVING内でSELECTの別名を使えるかはDBによるため、ここでは集計式を直接書いている。

参考：[PostgreSQL：GROUP BYとHAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)。

---

[前：GROUP BY句：グループごとの集計](SQL-Functions-Group-By) | [④の目次へ戻る](SQL-Functions) | [次：UNION：検索結果をまとめる](SQL-Functions-Union)
