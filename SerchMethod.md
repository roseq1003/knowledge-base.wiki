**# SQL データ検索の基礎まとめ**



**## 1. SQLの基本形**



SQLでデータを検索するときは、主に \`SELECT\` 文を使う。



\`\`\`sql

SELECT 列名

FROM テーブル名

WHERE 条件

ORDER BY 列名;

\`\`\`



例：



\`\`\`sql

SELECT name, age

FROM users

WHERE age >= 20

ORDER BY age;

\`\`\`



主な役割：



\- \`SELECT\`：どの列を取得するか

\- \`FROM\`：どのテーブルから取得するか

\- \`WHERE\`：どの行を取得するか

\- \`ORDER BY\`：どの順番で表示するか



\---



**## 2. SELECT**



**### 役割**



取得したい列を指定する。



\`\`\`sql

SELECT name, age

FROM users;

\`\`\`



すべての列を取得する場合：



\`\`\`sql

SELECT \*

FROM users;

\`\`\`



ただし、実務では必要な列だけを指定するほうが一般的である。



\`\`\`sql

SELECT id, name, email

FROM users;

\`\`\`



\---



**## 3. 射影**



射影とは、**\*\*必要な列だけを取り出すこと\*\***&#x3067;す。



例えば次のテーブルがあるとする。



\| id | name | age | email |

\|---|---|---:|---|

\| 1 | 山田 | 25 | yamada\@example.com |

\| 2 | 佐藤 | 30 | sato\@example.com |



\`\`\`sql

SELECT name, age

FROM users;

\`\`\`



結果：



\| name | age |

\|---|---:|

\| 山田 | 25 |

\| 佐藤 | 30 |



SQLでは、基本的に \`SELECT\` によって射影を行う。



\---



**## 4. AS**



**### 役割**



\`AS\` は、列やテーブルに一時的な別名を付ける。



この別名を **\*\*エイリアス（alias）\*\*** と呼ぶ。



\`\`\`sql

SELECT name AS user_name

FROM users;

\`\`\`



計算結果に名前を付けることもできる。



\`\`\`sql

SELECT

    price,

    quantity,

    price \* quantity AS total_price

FROM orders;

\`\`\`



\---



**## 5. DISTINCT**



**### 役割**



重複した値を除外する。



\`\`\`sql

SELECT DISTINCT prefecture

FROM users;

\`\`\`



複数列の場合：



\`\`\`sql

SELECT DISTINCT prefecture, city

FROM users;

\`\`\`



この場合は、\`prefecture\` と \`city\` の組み合わせが重複している行が除外される。



\---



**## 6. WHERE**



**### 役割**



取得する行を条件で絞り込む。



\`\`\`sql

SELECT \*

FROM users

WHERE age >= 20;

\`\`\`



\---



**## 7. 比較演算子**



\| 演算子 | 意味 |

\|---|---|

\| \`=\` | 等しい |

\| \`<>\` | 等しくない |

\| \`!=\` | 等しくない |

\| \`>\` | より大きい |

\| \`<\` | より小さい |

\| \`>=\` | 以上 |

\| \`<=\` | 以下 |



例：



\`\`\`sql

WHERE age = 20

\`\`\`



\`\`\`sql

WHERE age <> 20

\`\`\`



\`\`\`sql

WHERE age >= 20

\`\`\`



\`\`\`sql

WHERE age < 30

\`\`\`



\---



**## 8. 文字列の比較**



文字列は通常 \`'\` で囲む。



\`\`\`sql

SELECT \*

FROM users

WHERE name = '山田';

\`\`\`



数値は囲まない。



\`\`\`sql

WHERE age = 20

\`\`\`



文字列は囲む。



\`\`\`sql

WHERE prefecture = '東京都'

\`\`\`



\---



**## 9. AND**



**### 役割**



複数の条件&#x3092;**\*\*すべて満たす\*\***&#x5834;合に使う。



\`\`\`sql

SELECT \*

FROM users

WHERE age >= 20

  AND prefecture = '東京都';

\`\`\`



\---



**## 10. OR**



**### 役割**



複数の条件のうち、**\*\*どれか1つでも満たす\*\***&#x5834;合に使う。



\`\`\`sql

SELECT \*

FROM users

WHERE prefecture = '東京都'

   OR prefecture = '大阪府';

\`\`\`



\---



**## 11. NOT**



**### 役割**



条件を否定する。



\`\`\`sql

SELECT \*

FROM users

WHERE NOT prefecture = '東京都';

\`\`\`



または：



\`\`\`sql

WHERE prefecture <> '東京都'

\`\`\`



\---



**## 12. AND・OR・NOTの組み合わせ**



\`\`\`sql

SELECT \*

FROM users

WHERE age >= 20

  AND (

      prefecture = '東京都'

      OR prefecture = '大阪府'

  );

\`\`\`



\`AND\` と \`OR\` を混ぜる場合は、意図を明確にするために \`()\` を使うと安全である。



\---



**## 13. IN**



**### 役割**



「この中のどれかに一致する」という条件を書くときに使う。



\`\`\`sql

SELECT \*

FROM users

WHERE prefecture IN ('東京都', '大阪府', '福岡県');

\`\`\`



これは次とほぼ同じ意味である。



\`\`\`sql

SELECT \*

FROM users

WHERE prefecture = '東京都'

   OR prefecture = '大阪府'

   OR prefecture = '福岡県';

\`\`\`



**### NOT IN**



\`\`\`sql

SELECT \*

FROM users

WHERE prefecture NOT IN ('東京都', '大阪府');

\`\`\`



\---



**## 14. LIKE**



**### 役割**



文字列の部分一致検索に使う。



\| 記号 | 意味 |

\|---|---|

\| \`%\` | 0文字以上の任意の文字 |

\| \`\_\` | 任意の1文字 |



前方一致：



\`\`\`sql

WHERE name LIKE '山%'

\`\`\`



後方一致：



\`\`\`sql

WHERE name LIKE '%田'

\`\`\`



部分一致：



\`\`\`sql

WHERE name LIKE '%山%'

\`\`\`



1文字だけ任意：



\`\`\`sql

WHERE code LIKE 'A_1'

\`\`\`



\---



**## 15. 日付**



日付も条件として検索できる。



\`\`\`sql

SELECT \*

FROM users

WHERE created_at = '2026-09-26';

\`\`\`



日時型の場合は、範囲指定のほうが安全である。



\`\`\`sql

SELECT \*

FROM users

WHERE created_at >= '2026-09-26 00:00:00'

  AND created_at <  '2026-09-27 00:00:00';

\`\`\`



\---



**## 16. BETWEEN**



範囲を指定する。



\`\`\`sql

SELECT \*

FROM users

WHERE age BETWEEN 20 AND 29;

\`\`\`



これは次とほぼ同じです。



\`\`\`sql

WHERE age >= 20

  AND age <= 29

\`\`\`



\`BETWEEN\` は両端を含む。



\---



**## 17. ORDER BY**



**### 役割**



検索結果の並び順を指定する。



\`\`\`sql

SELECT \*

FROM users

ORDER BY age;

\`\`\`



**### ASC**



昇順：



\`\`\`sql

ORDER BY age ASC;

\`\`\`



**### DESC**



降順：



\`\`\`sql

ORDER BY age DESC;

\`\`\`



最新データを上に出す例：



\`\`\`sql

SELECT \*

FROM orders

ORDER BY created_at DESC;

\`\`\`



\---



**## 18. 複数条件で ORDER BY**



\`\`\`sql

SELECT \*

FROM users

ORDER BY prefecture ASC, age DESC;

\`\`\`



意味：



1\. 都道府県を昇順

2\. 同じ都道府県の中では年齢を降順



\---



**## 19. NULL**



\`NULL\` は、**\*\*値が存在しない・不明\*\***&#x3068;いう状態である。



\`NULL\` は、空文字 \`''\` や \`0\` とは別物である。



\---



**## 20. IS NULL**



\`\`\`sql

SELECT \*

FROM users

WHERE phone IS NULL;

\`\`\`



\`phone = NULL\` とは書かない。



\---



**## 21. IS NOT NULL**



\`\`\`sql

SELECT \*

FROM users

WHERE phone IS NOT NULL;

\`\`\`



\---



**## 22. NULLと空文字の違い**



空文字：



\`\`\`sql

WHERE phone = ''

\`\`\`



NULL：



\`\`\`sql

WHERE phone IS NULL

\`\`\`



\---



**## 23. LIMIT**



検索結果の件数を制限する。



\`\`\`sql

SELECT \*

FROM users

LIMIT 10;

\`\`\`



最新10件：



\`\`\`sql

SELECT \*

FROM orders

ORDER BY created_at DESC

LIMIT 10;

\`\`\`



※ SQL Serverでは \`TOP\`、一部DBでは \`FETCH FIRST\` などを使う。



\---



**## 24. OFFSET**



先頭から一定件数を飛ばす。



\`\`\`sql

SELECT \*

FROM users

LIMIT 10

OFFSET 20;

\`\`\`



ページネーションなどで使われる。



\---



**## 25. 計算**



\`\`\`sql

SELECT

    price,

    quantity,

    price \* quantity AS total

FROM orders;

\`\`\`



\| 演算子 | 意味 |

\|---|---|

\| \`+\` | 足し算 |

\| \`-\` | 引き算 |

\| \`\*\` | 掛け算 |

\| \`/\` | 割り算 |



\---



**## 26. 集計関数**



**### COUNT**



件数：



\`\`\`sql

SELECT COUNT(\*)

FROM users;

\`\`\`



**### SUM**



合計：



\`\`\`sql

SELECT SUM(price)

FROM orders;

\`\`\`



**### AVG**



平均：



\`\`\`sql

SELECT AVG(age)

FROM users;

\`\`\`



**### MAX**



最大値：



\`\`\`sql

SELECT MAX(age)

FROM users;

\`\`\`



**### MIN**



最小値：



\`\`\`sql

SELECT MIN(age)

FROM users;

\`\`\`



\---



**## 27. GROUP BY**



データをグループに分けて集計する。



\`\`\`sql

SELECT

    prefecture,

    COUNT(\*) AS user_count

FROM users

GROUP BY prefecture;

\`\`\`



\---



**## 28. HAVING**



集計した結果に条件を指定する。



\`\`\`sql

SELECT

    prefecture,

    COUNT(\*) AS user_count

FROM users

GROUP BY prefecture

HAVING COUNT(\*) >= 10;

\`\`\`



**### WHEREとの違い**



\- \`WHERE\`：集計する前の行を絞る

\- \`HAVING\`：集計した後のグループを絞る



\---



**## 29. SQLを書く基本的な順番**



\`\`\`sql

SELECT

FROM

WHERE

GROUP BY

HAVING

ORDER BY

LIMIT

\`\`\`



例：



\`\`\`sql

SELECT

    prefecture,

    COUNT(\*) AS user_count

FROM users

WHERE age >= 20

GROUP BY prefecture

HAVING COUNT(\*) >= 10

ORDER BY user_count DESC

LIMIT 5;

\`\`\`



\---



**## 30. SQLの論理的な処理順序**



概念的には次のように処理される。



\`\`\`text

FROM

↓

WHERE

↓

GROUP BY

↓

HAVING

↓

SELECT

↓

DISTINCT

↓

ORDER BY

↓

LIMIT

\`\`\`



\---



**## 31. よく使う検索条件まとめ**



完全一致：



\`\`\`sql

WHERE name = '山田'

\`\`\`



不一致：



\`\`\`sql

WHERE name <> '山田'

\`\`\`



数値以上：



\`\`\`sql

WHERE age >= 20

\`\`\`



数値範囲：



\`\`\`sql

WHERE age BETWEEN 20 AND 29

\`\`\`



複数候補：



\`\`\`sql

WHERE prefecture IN ('東京都', '大阪府')

\`\`\`



部分一致：



\`\`\`sql

WHERE name LIKE '%山%'

\`\`\`



NULL：



\`\`\`sql

WHERE phone IS NULL

\`\`\`



NULLではない：



\`\`\`sql

WHERE phone IS NOT NULL

\`\`\`



AND：



\`\`\`sql

WHERE age >= 20

  AND prefecture = '東京都'

\`\`\`



OR：



\`\`\`sql

WHERE prefecture = '東京都'

   OR prefecture = '大阪府'

\`\`\`



NOT：



\`\`\`sql

WHERE NOT age < 20

\`\`\`



\---



**## 32. 実践例**



\`products\` テーブル：



\| id | name | category | price | stock | created_at |

\|---|---|---|---:|---:|---|

\| 1 | ノートPC | PC | 120000 | 10 | 2026-01-10 |

\| 2 | マウス | PC | 3000 | 30 | 2026-02-01 |

\| 3 | キーボード | PC | 8000 | NULL | 2026-03-15 |

\| 4 | デスク | 家具 | 25000 | 5 | 2026-04-01 |



PCカテゴリー：



\`\`\`sql

SELECT \*

FROM products

WHERE category = 'PC';

\`\`\`



10,000円以上：



\`\`\`sql

SELECT \*

FROM products

WHERE price >= 10000;

\`\`\`



PCで10,000円以上：



\`\`\`sql

SELECT \*

FROM products

WHERE category = 'PC'

  AND price >= 10000;

\`\`\`



PCまたは家具：



\`\`\`sql

SELECT \*

FROM products

WHERE category IN ('PC', '家具');

\`\`\`



名前に「キー」が含まれる：



\`\`\`sql

SELECT \*

FROM products

WHERE name LIKE '%キー%';

\`\`\`



在庫数が未入力：



\`\`\`sql

SELECT \*

FROM products

WHERE stock IS NULL;

\`\`\`



値段が高い順：



\`\`\`sql

SELECT \*

FROM products

ORDER BY price DESC;

\`\`\`



値段が高い上位3件：



\`\`\`sql

SELECT \*

FROM products

ORDER BY price DESC

LIMIT 3;

\`\`\`



\---



**## 33. SELECT文を読むコツ**



\`\`\`sql

SELECT

    name AS product_name,

    price

FROM products

WHERE category IN ('PC', 'スマートフォン')

  AND price >= 5000

  AND name LIKE '%Pro%'

ORDER BY price DESC

LIMIT 10;

\`\`\`



日本語にすると：



1\. \`name\` を \`product_name\` という名前で取得

2\. \`price\` も取得

3\. \`products\` テーブルから

4\. \`category\` がPCまたはスマートフォン

5\. \`price\` が5000以上

6\. \`name\` に \`Pro\` を含む

7\. \`price\` が高い順

8\. 上位10件を取得



\---



**## 34. 最低限覚えておきたいもの**



\`\`\`text

SELECT

FROM

WHERE



\=

<>

\>

<

\>=

<=



AND

OR

NOT



IN

BETWEEN

LIKE



IS NULL

IS NOT NULL



ORDER BY

ASC

DESC



DISTINCT



LIMIT



COUNT

SUM

AVG

MAX

MIN



GROUP BY

HAVING

\`\`\`



\---



**## 35. SQL検索の考え方**



\`\`\`text

① どのテーブル？

        ↓

      FROM



② どのデータ？

        ↓

      WHERE



③ どの列？

        ↓

      SELECT



④ グループ化する？

        ↓

      GROUP BY



⑤ 集計結果を絞る？

        ↓

      HAVING



⑥ どう並べる？

        ↓

      ORDER BY



⑦ 何件取得する？

        ↓

      LIMIT

\`\`\`



例：



\`\`\`sql

SELECT name, age

FROM users

WHERE prefecture = '東京都'

  AND age >= 20

ORDER BY age DESC

LIMIT 10;

\`\`\`



\---



**# 追加で覚えておくと便利な基礎**



**## 36. JOIN**



複数テーブルを結合する。



\`\`\`sql

SELECT

    users.name,

    orders.id

FROM users

JOIN orders

    ON users.id = orders.user_id;

\`\`\`



**### INNER JOIN**



両方のテーブルで条件が一致する行だけを取得する。



\`\`\`sql

SELECT \*

FROM users

INNER JOIN orders

    ON users.id = orders.user_id;

\`\`\`



**### LEFT JOIN**



左側のテーブルをすべて残す。



\`\`\`sql

SELECT \*

FROM users

LEFT JOIN orders

    ON users.id = orders.user_id;

\`\`\`



\---



**## 37. サブクエリ**



SQLの中に別のSQLを書く方法である。



\`\`\`sql

SELECT \*

FROM users

WHERE age > (

    SELECT AVG(age)

    FROM users

);

\`\`\`



平均年齢より年上のユーザーを取得する。



\---



**## 38. CASE**



条件によって表示内容を変える。



\`\`\`sql

SELECT

    name,

    age,

    CASE

        WHEN age >= 20 THEN '成人'

        ELSE '未成年'

    END AS age_group

FROM users;

\`\`\`



\---



**## 39. COALESCE**



NULLの代わりに別の値を表示する。



\`\`\`sql

SELECT

    name,

    COALESCE(phone, '未登録') AS phone

FROM users;

\`\`\`



\---



**## 40. 文字列関数**



DBによって使える関数名が異なることがある。



**### LENGTH**



文字数を取得：



\`\`\`sql

SELECT LENGTH(name)

FROM users;

\`\`\`



**### UPPER**



大文字に変換：



\`\`\`sql

SELECT UPPER(name)

FROM users;

\`\`\`



**### LOWER**



小文字に変換：



\`\`\`sql

SELECT LOWER(name)

FROM users;

\`\`\`



\---



**## 41. 日付関数**



DBによって書き方が異なる。



例：



\`\`\`sql

SELECT CURRENT_DATE;

\`\`\`



現在日時：



\`\`\`sql

SELECT CURRENT_TIMESTAMP;

\`\`\`



\---



**## 42. INSERT**



データを追加する。



\`\`\`sql

INSERT INTO users (

    name,

    age

)

VALUES (

    '山田',

    25

);

\`\`\`



\---



**## 43. UPDATE**



データを更新する。



\`\`\`sql

UPDATE users

SET age = 26

WHERE id = 1;

\`\`\`



\`WHERE\` を忘れると大量のデータを書き換える可能性があるため、注意が必要である。



\---



**## 44. DELETE**



データを削除する。



\`\`\`sql

DELETE FROM users

WHERE id = 1;

\`\`\`



\`WHERE\` を忘れると全行削除になる可能性があるため、注意が必要である。



\---



**# まとめ**



SQLの検索では、まず次の流れを理解すると覚えやすくなる。



\`\`\`text

FROM

どのテーブルから



WHERE

どの行を



SELECT

どの列を



GROUP BY

どうまとめるか



HAVING

集計結果をどう絞るか



ORDER BY

どう並べるか



LIMIT

何件取るか

\`\`\`



特に最初は次の項目を重点的に覚えるとよい。



\- \`SELECT\`

\- \`FROM\`

\- \`WHERE\`

\- 比較演算子

\- \`AND\`

\- \`OR\`

\- \`NOT\`

\- \`IN\`

\- \`LIKE\`

\- \`BETWEEN\`

\- \`NULL\`

\- \`IS NULL\`

\- \`ORDER BY\`

\- \`ASC\`

\- \`DESC\`

\- \`DISTINCT\`

\- \`LIMIT\`

\- \`COUNT\`

\- \`SUM\`

\- \`AVG\`

\- \`MAX\`

\- \`MIN\`

\- \`GROUP BY\`

\- \`HAVING\`

\- \`JOIN\`

\- \`CASE\`



これらを理解すると、SQLの基本的な検索・絞り込み・並び替え・集計・結合まで扱えるようになる。
