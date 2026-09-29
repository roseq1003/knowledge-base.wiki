[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# ROUND・TRUNC・MOD：数値の丸めと余り

## 特徴と基本形

| 関数 | 基本形（Oracle 19c） | 用途 |
| --- | --- | --- |
| ROUND | `ROUND(数値, 桁数)` | 指定桁に丸める |
| TRUNC | `TRUNC(数値, 桁数)` | 指定桁より下を切り捨てる |
| MOD | `MOD(数値, 除数)` | 割り算の余りを求める |

桁数が2なら小数第2位、0なら整数、-1なら十の位まで残す。`ROUND` と `TRUNC` は桁数を省略すると0になる。

## SQL例と結果（Oracle 19c）

```sql
SELECT ROUND(123.456, 2) AS rounded,
       TRUNC(123.456, 2) AS truncated,
       MOD(10, 3) AS remainder
FROM dual;
-- 123.46 / 123.45 / 1

SELECT ROUND(125, -1), TRUNC(125, -1), TRUNC(-12.9)
FROM dual;
-- 130 / 120 / -12
```

`dual` はOracleで定数や関数の結果を取得するときに使う表である。端数処理にはROUND、端数を取り除く処理にはTRUNC、偶数判定には `MOD(値, 2) = 0` が使える。

## 注意点・DBによる違い

TRUNCの切り捨ては0に近づける処理である。`TRUNC(-12.9)` は-12であり、より小さい整数を返す `FLOOR(-12.9)` の-13とは異なる。

MySQL 8.4では `TRUNCATE(123.456, 2)` を使う。これは表を空にする `TRUNCATE TABLE` とは別である。SQL Serverでは余りに `%` を使う。

丸めは数値型にも依存する。金額などではDECIMALやNUMBERなどの正確な数値型を使い、業務上の端数処理を決める。除数0はDB間で扱いが異なるため、MODの除数には0を渡さない。

参考：[Oracle：ROUND](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ROUND-number.html)、[TRUNC](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/TRUNC-number.html)、[MOD](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/MOD.html)、[MySQL：数値関数](https://dev.mysql.com/doc/refman/8.4/en/mathematical-functions.html)。

---

[前：CONCAT・SUBSTRING：文字列の連結と切り出し](SQL-Functions-Strings) | [④の目次へ戻る](SQL-Functions) | [次：DATE_FORMAT・DATEPART：日付の整形と取り出し](SQL-Functions-Dates)
