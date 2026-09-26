[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# NULLの扱い

## NULL

`NULL` は、**値が存在しない・不明**という状態である。

`NULL` は、空文字 `''` や `0` とは別物である。

## IS NULL

```sql
SELECT *
FROM users
WHERE phone IS NULL;
```

`phone = NULL` とは書かない。

## IS NOT NULL

```sql
SELECT *
FROM users
WHERE phone IS NOT NULL;
```

## NULLと空文字の違い

空文字：

```sql
WHERE phone = ''
```

NULL：

```sql
WHERE phone IS NULL
```

## COALESCE

NULLの代わりに別の値を表示する。

```sql
SELECT
    name,
    COALESCE(phone, '未登録') AS phone
FROM users;
```

---

[前：並べ替え・取得件数](SQL-Search-Sort) | [目次へ戻る](SerchMethod) | [次：計算・集計・GROUP BY・HAVING](SQL-Search-Aggregates)
