[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# TO_CHAR・TO_NUMBER：文字列と数値の変換

## 特徴と基本形（Oracle 19c）

| 関数 | 基本形 | 用途 |
| --- | --- | --- |
| TO_CHAR | `TO_CHAR(日付または数値, 書式)` | 表示用の文字列に変換する |
| TO_NUMBER | `TO_NUMBER(文字列 [, 書式])` | 計算に使う数値に変換する |

関数名のアンダースコアは半角の `_` を使う。

## SQL例と結果

```sql
SELECT TO_CHAR(DATE '2026-09-29', 'YYYY/MM/DD') AS display_date,
       TO_CHAR(1234, 'FM999,999') AS display_amount
FROM dual;
-- 2026/09/29 / 1,234

SELECT TO_NUMBER('1234') + 100 AS amount
FROM dual;
-- 1334
```

`YYYY` は西暦、`MM` は月、`DD` は日である。時分秒には `HH24:MI:SS` を使う。月のMMと分のMIを区別する。`FM` は数値整形で付く埋め込み用の空白を抑える。

## 注意点

TO_CHARの結果は文字列である。表示用の整形は最後に行い、合計や比較には元の数値・日付を使う。数値を文字列として並べると、数値の大小と一致しないことがある。

TO_NUMBERに `'abc'` など数値として解釈できない文字列を渡すと変換エラーになる。小数点・桁区切りを含む入力は、書式やNLS設定を確認する。暗黙の型変換に頼らず、入力の形式をそろえる。

このページの例はOracle 19c向けである。他のDBに移す場合は `CAST`・`CONVERT` など、対象DBの変換方法を確認する。

参考：[Oracle：TO_CHAR（日付）](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/TO_CHAR-datetime.html)、[TO_CHAR（数値）](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/TO_CHAR-number.html)、[TO_NUMBER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/TO_NUMBER.html)。

---

[前：DATE_FORMAT・DATEPART：日付の整形と取り出し](SQL-Functions-Dates) | [④の目次へ戻る](SQL-Functions) | [次：NVL：NULLを別の値に置き換える](SQL-Functions-Null)
