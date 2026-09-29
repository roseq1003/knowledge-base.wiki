[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# INTERSECT：両方に共通する行を取り出す

## 特徴と使い方

INTERSECTは左右の検索結果に共通する行を返す集合演算子である。積集合と呼ぶ。通常のINTERSECTは重複を取り除く。

```sql
SELECT 列 FROM 表A
INTERSECT
SELECT 列 FROM 表B;
```

## SQL例と結果

[UNIONのサンプル](SQL-Functions-Union)では、Aに1・2・2、Bに2・3がある。

```sql
SELECT customer_id FROM customers_a
INTERSECT
SELECT customer_id FROM customers_b
ORDER BY customer_id;
-- 2
```

Aに2が2行あっても、結果は2の1行である。2つのサービスを両方利用した顧客など、共通する対象を取り出すときに使える。

## 集合演算の比較

| 演算 | 意味 | サンプルでの結果 |
| --- | --- | --- |
| A UNION B | どちらかにある行 | 1, 2, 3 |
| A UNION ALL B | 両方の行を重複も含めて連結 | 1, 2, 2, 2, 3 |
| A MINUS B | Aだけにある行 | 1 |
| A INTERSECT B | 両方にある行 | 2 |

## 注意点

左右のSELECTの列数と対応するデータ型をそろえる。比較の単位は選択した行全体である。JOINのように別の表の列を横に追加する処理ではない。

Oracle 19c・PostgreSQL・SQL Server・MySQL 8.4で使える。MySQLの古いバージョンでは対応していない場合がある。`INTERSECT ALL` の対応状況もDBごとに異なるため、このページでは通常のINTERSECTを扱う。

複数の集合演算子を混ぜると優先順位にDB差がある。複雑な式はCTEや副問い合わせに分け、どの集合を先に作るかを明示する。

参考：[Oracle：集合演算子](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/The-UNION-ALL-INTERSECT-MINUS-Operators.html)、[MySQL：INTERSECT](https://dev.mysql.com/doc/refman/8.4/en/intersect.html)。

---

[前：MINUS：一方にだけ存在する行を取り出す](SQL-Functions-Minus) | [④の目次へ戻る](SQL-Functions)
