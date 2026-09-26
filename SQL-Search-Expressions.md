[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# CASE・文字列関数・日付関数

## CASE

条件によって表示内容を変える。

```sql
SELECT
    name,
    age,
    CASE
        WHEN age >= 20 THEN '成人'
        ELSE '未成年'
    END AS age_group
FROM users;
```

## 文字列関数

DBによって使える関数名が異なることがある。

### LENGTH

文字数を取得：

```sql
SELECT LENGTH(name)
FROM users;
```

### UPPER

大文字に変換：

```sql
SELECT UPPER(name)
FROM users;
```

### LOWER

小文字に変換：

```sql
SELECT LOWER(name)
FROM users;
```

## 日付関数

DBによって書き方が異なる。

例：

```sql
SELECT CURRENT_DATE;
```

現在日時：

```sql
SELECT CURRENT_TIMESTAMP;
```

---

[前：計算・集計・GROUP BY・HAVING](SQL-Search-Aggregates) | [目次へ戻る](SerchMethod) | [次：SQLの記述順・処理順・読み方](SQL-Search-Execution)
