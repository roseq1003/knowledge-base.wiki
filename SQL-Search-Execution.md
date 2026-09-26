[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# SQLの記述順・処理順・読み方

## SQLを書く基本的な順番

```sql
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
LIMIT
```

例：

```sql
SELECT
    prefecture,
    COUNT(*) AS user_count
FROM users
WHERE age >= 20
GROUP BY prefecture
HAVING COUNT(*) >= 10
ORDER BY user_count DESC
LIMIT 5;
```

## SQLの論理的な処理順序

概念的には次のように処理される。

```text
FROM
↓
WHERE
↓
GROUP BY
↓
HAVING
↓
SELECT
↓
DISTINCT
↓
ORDER BY
↓
LIMIT
```

## SELECT文を読むコツ

```sql
SELECT
    name AS product_name,
    price
FROM products
WHERE category IN ('PC', 'スマートフォン')
  AND price >= 5000
  AND name LIKE '%Pro%'
ORDER BY price DESC
LIMIT 10;
```

日本語にすると：

1. `name` を `product_name` という名前で取得
2. `price` も取得
3. `products` テーブルから
4. `category` がPCまたはスマートフォン
5. `price` が5000以上
6. `name` に `Pro` を含む
7. `price` が高い順
8. 上位10件を取得

## SQL検索の考え方

```text
① どのテーブル？
        ↓
      FROM

② どのデータ？
        ↓
      WHERE

③ どの列？
        ↓
      SELECT

④ グループ化する？
        ↓
      GROUP BY

⑤ 集計結果を絞る？
        ↓
      HAVING

⑥ どう並べる？
        ↓
      ORDER BY

⑦ 何件取得する？
        ↓
      LIMIT
```

例：

```sql
SELECT name, age
FROM users
WHERE prefecture = '東京都'
  AND age >= 20
ORDER BY age DESC
LIMIT 10;
```

---

[前：CASE・文字列関数・日付関数](SQL-Search-Expressions) | [目次へ戻る](SerchMethod) | [次：検索条件の早見表・実践例](SQL-Search-Examples)
