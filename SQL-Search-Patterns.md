[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# IN・LIKE・日付・BETWEEN

## IN

### 役割

「この中のどれかに一致する」という条件を書くときに使う。

```sql
SELECT *
FROM users
WHERE prefecture IN ('東京都', '大阪府', '福岡県');
```

これは次とほぼ同じ意味である。

```sql
SELECT *
FROM users
WHERE prefecture = '東京都'
   OR prefecture = '大阪府'
   OR prefecture = '福岡県';
```

### NOT IN

```sql
SELECT *
FROM users
WHERE prefecture NOT IN ('東京都', '大阪府');
```

## LIKE

### 役割

文字列の部分一致検索に使う。

| 記号 | 意味 |
|---|---|
| `%` | 0文字以上の任意の文字 |
| `_` | 任意の1文字 |

前方一致：

```sql
WHERE name LIKE '山%'
```

後方一致：

```sql
WHERE name LIKE '%田'
```

部分一致：

```sql
WHERE name LIKE '%山%'
```

1文字だけ任意：

```sql
WHERE code LIKE 'A_1'
```

## 日付

日付も条件として検索できる。

```sql
SELECT *
FROM users
WHERE created_at = '2026-09-26';
```

日時型の場合は、範囲指定のほうが安全である。

```sql
SELECT *
FROM users
WHERE created_at >= '2026-09-26 00:00:00'
  AND created_at <  '2026-09-27 00:00:00';
```

## BETWEEN

範囲を指定する。

```sql
SELECT *
FROM users
WHERE age BETWEEN 20 AND 29;
```

これは次とほぼ同じである。

```sql
WHERE age >= 20
  AND age <= 29
```

`BETWEEN` は両端を含む。

---

[前：WHERE・比較・論理演算子](SQL-Search-Conditions) | [目次へ戻る](SerchMethod) | [次：並べ替え・取得件数](SQL-Search-Sort)
