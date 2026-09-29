# ④ 代表的な関数

[SQLの目次](SQL-Index) | [SQL概要](SQLOverview)

文字列・数値・日付の加工、型変換、NULLの補完、集計の特徴と使い方をまとめる。集計と一緒に使う句や、検索結果の集合演算も扱う。

## 基本・仕組み

1. [CONCAT・SUBSTRING：文字列の連結と切り出し](SQL-Functions-Strings)
2. [ROUND・TRUNC・MOD：数値の丸めと余り](SQL-Functions-Numbers)
3. [DATE_FORMAT・DATEPART：日付の整形と取り出し](SQL-Functions-Dates)
4. [TO_CHAR・TO_NUMBER：文字列と数値の変換](SQL-Functions-Conversion)
5. [NVL：NULLを別の値に置き換える](SQL-Functions-Null)
6. [SUM・AVG・COUNT：合計・平均・件数](SQL-Functions-Aggregates)
7. [GROUP BY句：グループごとの集計](SQL-Functions-Group-By)
8. [HAVING句：集計結果の絞り込み](SQL-Functions-Having)
9. [UNION：検索結果をまとめる](SQL-Functions-Union)
10. [MINUS：一方にだけ存在する行を取り出す](SQL-Functions-Minus)
11. [INTERSECT：両方に共通する行を取り出す](SQL-Functions-Intersect)

## 最初に押さえる区別

| 分類 | 項目 | 役割 |
| --- | --- | --- |
| 単一行関数 | CONCAT・SUBSTRING・ROUND・TRUNC・MOD・DATE_FORMAT・DATEPART・TO_CHAR・TO_NUMBER・NVL | 各行の値を加工する |
| 集計関数 | SUM・AVG・COUNT | 複数行から集計値を求める |
| 句 | GROUP BY・HAVING | 集計単位を指定し、集計結果を絞る |
| 集合演算子 | UNION・MINUS・INTERSECT | 複数の検索結果を組み合わせる |

同じSQLでも、関数名・引数・NULLの扱いはDBによって異なる。文字列の例はMySQL 8.4、TRUNC・TO_CHAR・TO_NUMBER・NVL・MINUSの例はOracle 19c、DATEPARTの例はSQL Serverを対象とする。すべてを同じDBでそのまま実行する前提ではない。

## 実践

- [集計に使うサンプルデータと結果](SQL-Functions-Aggregates)
- [カテゴリごとの合計・平均・件数](SQL-Functions-Group-By)
- [WHEREとHAVINGを組み合わせる](SQL-Functions-Having)
- [集合演算の比較](SQL-Functions-Intersect)

## 関連ページ

- [①の入門：計算・集計・GROUP BY・HAVING](SQL-Search-Aggregates)
- [①の入門：CASE・文字列関数・日付関数](SQL-Search-Expressions)

記載例は各ページの公式資料に基づく学習用の例である。実DBでの動作確認は未実施であり、結果の表示桁数などはクライアントやデータ型によって異なる。
