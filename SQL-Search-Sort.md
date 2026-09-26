[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# 並べ替え・取得件数

## ORDER BY

### 役割

検索結果の並び順を指定する。

```sql
SELECT *
FROM users
ORDER BY age;
```

### ASC

昇順：

```sql
ORDER BY age ASC;
```

### DESC

降順：

```sql
ORDER BY age DESC;
```

最新データを上に出す例：

```sql
SELECT *
FROM orders
ORDER BY created_at DESC;
```

## 複数条件で ORDER BY

```sql
SELECT *
FROM users
ORDER BY prefecture ASC, age DESC;
```

意味：

1. 都道府県を昇順
2. 同じ都道府県の中では年齢を降順

## LIMIT

検索結果の件数を制限する。

```sql
SELECT *
FROM users
LIMIT 10;
```

最新10件：

```sql
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 10;
```

※ SQL Serverでは `TOP`、一部DBでは `FETCH FIRST` などを使う。

## OFFSET

先頭から一定件数を飛ばす。

```sql
SELECT *
FROM users
LIMIT 10
OFFSET 20;
```

ページネーションなどで使われる。

---

[前：IN・LIKE・日付・BETWEEN](SQL-Search-Patterns) | [目次へ戻る](SerchMethod) | [次：NULLの扱い](SQL-Search-Null)
