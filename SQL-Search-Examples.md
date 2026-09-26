[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# 検索条件の早見表・実践例

## よく使う検索条件まとめ

完全一致：

```sql
WHERE name = '山田'
```

不一致：

```sql
WHERE name <> '山田'
```

数値以上：

```sql
WHERE age >= 20
```

数値範囲：

```sql
WHERE age BETWEEN 20 AND 29
```

複数候補：

```sql
WHERE prefecture IN ('東京都', '大阪府')
```

部分一致：

```sql
WHERE name LIKE '%山%'
```

NULL：

```sql
WHERE phone IS NULL
```

NULLではない：

```sql
WHERE phone IS NOT NULL
```

AND：

```sql
WHERE age >= 20
  AND prefecture = '東京都'
```

OR：

```sql
WHERE prefecture = '東京都'
   OR prefecture = '大阪府'
```

NOT：

```sql
WHERE NOT age < 20
```

## 実践例

`products` テーブル：

| id | name | category | price | stock | created_at |
|---|---|---|---:|---:|---|
| 1 | ノートPC | PC | 120000 | 10 | 2026-01-10 |
| 2 | マウス | PC | 3000 | 30 | 2026-02-01 |
| 3 | キーボード | PC | 8000 | NULL | 2026-03-15 |
| 4 | デスク | 家具 | 25000 | 5 | 2026-04-01 |

PCカテゴリー：

```sql
SELECT *
FROM products
WHERE category = 'PC';
```

10,000円以上：

```sql
SELECT *
FROM products
WHERE price >= 10000;
```

PCで10,000円以上：

```sql
SELECT *
FROM products
WHERE category = 'PC'
  AND price >= 10000;
```

PCまたは家具：

```sql
SELECT *
FROM products
WHERE category IN ('PC', '家具');
```

名前に「キー」が含まれる：

```sql
SELECT *
FROM products
WHERE name LIKE '%キー%';
```

在庫数が未入力：

```sql
SELECT *
FROM products
WHERE stock IS NULL;
```

値段が高い順：

```sql
SELECT *
FROM products
ORDER BY price DESC;
```

値段が高い上位3件：

```sql
SELECT *
FROM products
ORDER BY price DESC
LIMIT 3;
```

## 最低限覚えておきたいもの

```text
SELECT
FROM
WHERE

=
<>
>
<
>=
<=

AND
OR
NOT

IN
BETWEEN
LIKE

IS NULL
IS NOT NULL

ORDER BY
ASC
DESC

DISTINCT

LIMIT

COUNT
SUM
AVG
MAX
MIN

GROUP BY
HAVING
```

## 検索のまとめ

SQLの検索では、まず次の流れを理解すると覚えやすくなる。

```text
FROM
どのテーブルから

WHERE
どの行を

SELECT
どの列を

GROUP BY
どうまとめるか

HAVING
集計結果をどう絞るか

ORDER BY
どう並べるか

LIMIT
何件取るか
```

特に最初は次の項目を重点的に覚えるとよい。

- `SELECT`
- `FROM`
- `WHERE`
- 比較演算子
- `AND`
- `OR`
- `NOT`
- `IN`
- `LIKE`
- `BETWEEN`
- `NULL`
- `IS NULL`
- `ORDER BY`
- `ASC`
- `DESC`
- `DISTINCT`
- `LIMIT`
- `COUNT`
- `SUM`
- `AVG`
- `MAX`
- `MIN`
- `GROUP BY`
- `HAVING`
- `JOIN`
- `CASE`

これらを理解すると、SQLの基本的な検索・絞り込み・並び替え・集計・結合まで扱えるようになる。

---

[前：SQLの記述順・処理順・読み方](SQL-Search-Execution) | [目次へ戻る](SerchMethod)
