[SQL概要](SQLOverview) › [① データの検索](SerchMethod)

# SELECTの基本・列の選択

## SQLの基本形

SQLでデータを検索するときは、主に `SELECT` 文を使う。

```sql
SELECT 列名
FROM テーブル名
WHERE 条件
ORDER BY 列名;
```

例：

```sql
SELECT name, age
FROM users
WHERE age >= 20
ORDER BY age;
```

主な役割：

- `SELECT`：どの列を取得するか
- `FROM`：どのテーブルから取得するか
- `WHERE`：どの行を取得するか
- `ORDER BY`：どの順番で表示するか

## SELECT

### 役割

取得したい列を指定する。

```sql
SELECT name, age
FROM users;
```

すべての列を取得する場合：

```sql
SELECT *
FROM users;
```

ただし、実務では必要な列だけを指定するほうが一般的である。

```sql
SELECT id, name, email
FROM users;
```

## 射影

射影とは、**必要な列だけを取り出すこと**である。

例えば次のテーブルがあるとする。

| id | name | age | email |
|---|---|---:|---|
| 1 | 山田 | 25 | yamada@example.com |
| 2 | 佐藤 | 30 | sato@example.com |

```sql
SELECT name, age
FROM users;
```

結果：

| name | age |
|---|---:|
| 山田 | 25 |
| 佐藤 | 30 |

SQLでは、基本的に `SELECT` によって射影を行う。

## AS

### 役割

`AS` は、列やテーブルに一時的な別名を付ける。

この別名を **エイリアス（alias）** と呼ぶ。

```sql
SELECT name AS user_name
FROM users;
```

計算結果に名前を付けることもできる。

```sql
SELECT
    price,
    quantity,
    price * quantity AS total_price
FROM orders;
```

## DISTINCT

### 役割

重複した値を除外する。

```sql
SELECT DISTINCT prefecture
FROM users;
```

複数列の場合：

```sql
SELECT DISTINCT prefecture, city
FROM users;
```

この場合は、`prefecture` と `city` の組み合わせが重複している行が除外される。

---

[目次へ戻る](SerchMethod) | [次：WHERE・比較・論理演算子](SQL-Search-Conditions)
