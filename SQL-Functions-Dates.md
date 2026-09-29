[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# DATE_FORMAT・DATEPART：日付の整形と取り出し

## 特徴

日付の「表示形式を変える」処理と、「年・月などの一部分を取り出す」処理を区別する。

| 関数 | 対象DB | 戻り値・用途 |
| --- | --- | --- |
| DATE_FORMAT | MySQL 8.4 | 日付を指定形式の文字列にする |
| DATEPART | SQL Server | 年・月・日などを整数で取り出す |

## DATE_FORMATの使い方（MySQL 8.4）

基本形は `DATE_FORMAT(日付, 書式)` である。

```sql
SELECT DATE_FORMAT('2026-09-29 14:05:06', '%Y/%m/%d') AS display_date;
-- 2026/09/29

SELECT DATE_FORMAT('2026-09-29 14:05:06', '%Y-%m-%d %H:%i:%s') AS display_time;
-- 2026-09-29 14:05:06
```

| 書式 | 意味 |
| --- | --- |
| %Y | 西暦4桁 |
| %m | 月2桁 |
| %d | 日2桁 |
| %H | 時（00〜23） |
| %i | 分 |
| %s | 秒 |

月は `%m`、分は `%i` である。整形後は文字列になるため、日付計算には元の日付型の値を使う。

## DATEPARTの使い方（SQL Server）

基本形は `DATEPART(取り出す部分, 日付)` である。

```sql
SELECT DATEPART(year, CAST('20260929' AS date)) AS year_value,
       DATEPART(month, CAST('20260929' AS date)) AS month_value,
       DATEPART(day, CAST('20260929' AS date)) AS day_value;
-- 2026 / 9 / 29
```

`year`・`month`・`day` は引用符で囲まない。曜日や週番号は設定の影響を受けるため、単純な年・月・日の抽出と同じ感覚で使わない。

年をまたぐ月別集計では「月」だけでまとめると別の年の同じ月が混ざる。「年と月」の組み合わせで分類する。

参考：[MySQL：DATE_FORMAT](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_date-format)、[Microsoft：DATEPART](https://learn.microsoft.com/en-us/sql/t-sql/functions/datepart-transact-sql)。

---

[前：ROUND・TRUNC・MOD：数値の丸めと余り](SQL-Functions-Numbers) | [④の目次へ戻る](SQL-Functions) | [次：TO_CHAR・TO_NUMBER：文字列と数値の変換](SQL-Functions-Conversion)
