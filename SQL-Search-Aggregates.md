[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# 計算・集計・GROUP BY・HAVING

## 計算

```sql
SELECT
    price,
    quantity,
    price * quantity AS total
FROM orders;
```

| 演算子 | 意味 |
|---|---|
| `+` | 足し算 |
| `-` | 引き算 |
| `*` | 掛け算 |
| `/` | 割り算 |

## 集計関数

### COUNT

件数：

```sql
SELECT COUNT(*)
FROM users;
```

### SUM

合計：

```sql
SELECT SUM(price)
FROM orders;
```

### AVG

平均：

```sql
SELECT AVG(age)
FROM users;
```

### MAX

最大値：

```sql
SELECT MAX(age)
FROM users;
```

### MIN

最小値：

```sql
SELECT MIN(age)
FROM users;
```

## GROUP BY

データをグループに分けて集計する。

```sql
SELECT
    prefecture,
    COUNT(*) AS user_count
FROM users
GROUP BY prefecture;
```

## HAVING

集計した結果に条件を指定する。

```sql
SELECT
    prefecture,
    COUNT(*) AS user_count
FROM users
GROUP BY prefecture
HAVING COUNT(*) >= 10;
```

### WHEREとの違い

- `WHERE`：集計する前の行を絞る
- `HAVING`：集計した後のグループを絞る

---

[前：NULLの扱い](SQL-Search-Null) | [目次へ戻る](SerchMethod) | [次：CASE・文字列関数・日付関数](SQL-Search-Expressions)
