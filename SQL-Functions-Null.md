[SQLの目次](SQL-Index) › [④ 代表的な関数](SQL-Functions)

# NVL：NULLを別の値に置き換える

## 特徴と使い方（Oracle 19c）

基本形は `NVL(値, NULLの場合の代替値)` である。第1引数がNULLなら第2引数を返し、NULLでなければ元の値を返す。

```sql
SELECT NVL(NULL, 0) AS amount,
       NVL(500, 0) AS existing_amount,
       NVL(CAST(NULL AS VARCHAR2(20)), '未登録') AS display_name
FROM dual;
-- 0 / 500 / 未登録
```

NULLを含む通常の足し算はNULLになるため、未設定の手当を0として計算する場合などに使う。

```sql
-- employeesにsalary（給与）とallowance（手当）がある場合
SELECT salary + NVL(allowance, 0) AS total_pay
FROM employees;
```

salaryが300000、allowanceがNULLなら結果は300000になる。

## 集計と組み合わせるとき

`AVG(NVL(amount, 0))` はNULLも0として平均の分母に含める。`NVL(AVG(amount), 0)` はNULLを除いて平均を求め、その結果がNULLのときだけ0にする。意味が異なるため、欠損値を0とみなしてよいかを先に決める。

## 注意点・DBによる違い

代替値は元の値と型をそろえる。数値列に `'未登録'` を指定すると、型変換エラーになることがある。NULLの判定条件には `IS NULL` を使い、`= NULL` とは書かない。

NVLはOracleの関数である。複数DBで共通に使いやすい表現として `COALESCE(値, 代替値)` がある。COALESCEは複数の引数から最初のNULLでない値を返すが、型決定などの仕様までNVLと完全に同じではない。

参考：[Oracle：NVL](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/NVL.html)。

---

[前：TO_CHAR・TO_NUMBER：文字列と数値の変換](SQL-Functions-Conversion) | [④の目次へ戻る](SQL-Functions) | [次：SUM・AVG・COUNT：合計・平均・件数](SQL-Functions-Aggregates)
