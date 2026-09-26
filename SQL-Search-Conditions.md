[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# WHERE・比較・論理演算子

## WHERE

### 役割

取得する行を条件で絞り込む。

```sql
SELECT *
FROM users
WHERE age >= 20;
```

## 比較演算子

| 演算子 | 意味 |
|---|---|
| `=` | 等しい |
| `<>` | 等しくない |
| `!=` | 等しくない |
| `>` | より大きい |
| `<` | より小さい |
| `>=` | 以上 |
| `<=` | 以下 |

例：

```sql
WHERE age = 20
```

```sql
WHERE age <> 20
```

```sql
WHERE age >= 20
```

```sql
WHERE age < 30
```

## 文字列の比較

文字列は通常 `'` で囲む。

```sql
SELECT *
FROM users
WHERE name = '山田';
```

数値は囲まない。

```sql
WHERE age = 20
```

文字列は囲む。

```sql
WHERE prefecture = '東京都'
```

## AND

### 役割

複数の条件を**すべて満たす**場合に使う。

```sql
SELECT *
FROM users
WHERE age >= 20
  AND prefecture = '東京都';
```

## OR

### 役割

複数の条件のうち、**どれか1つでも満たす**場合に使う。

```sql
SELECT *
FROM users
WHERE prefecture = '東京都'
   OR prefecture = '大阪府';
```

## NOT

### 役割

条件を否定する。

```sql
SELECT *
FROM users
WHERE NOT prefecture = '東京都';
```

または：

```sql
WHERE prefecture <> '東京都'
```

## AND・OR・NOTの組み合わせ

```sql
SELECT *
FROM users
WHERE age >= 20
  AND (
      prefecture = '東京都'
      OR prefecture = '大阪府'
  );
```

`AND` と `OR` を混ぜる場合は、意図を明確にするために `()` を使うと安全である。

---

[前：SELECTの基本・列の選択](SQL-Search-Basics) | [目次へ戻る](SerchMethod) | [次：IN・LIKE・日付・BETWEEN](SQL-Search-Patterns)
