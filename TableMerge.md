<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>SQL 表の結合と副問い合わせ</span></h1><h2><span>1. 表の結合</span></h2><h3><span>概念</span></h3><p><span>表の結合とは、</span><strong><span>複数のテーブルに分かれているデータを、共通する列を使って1つの検索結果として扱うこと</span></strong><span>である。</span></p><p><span>例えば、次の2つのテーブルがあるとする。</span></p><h3><span>users テーブル</span></h3>
id | name
-- | --
1 | 山田
2 | 佐藤
3 | 鈴木

<p><span>これは相関副問い合わせでもある。</span></p><div><hr></div><h2><span>35. 副問い合わせを含むINSERT</span></h2><h3><span>INSERT ... SELECT</span></h3><p><code><span>INSERT</span></code><span> では、</span><code><span>VALUES</span></code><span> の代わりに </span><code><span>SELECT</span></code><span> の結果を登録できる。</span></p><p><span>基本形：</span></p><pre><code><span>INSERT INTO 登録先テーブル (
    列1,
    列2
)
SELECT
    列1,
    列2
FROM 元テーブル
WHERE 条件;</span></code></pre><div><hr></div><h2><span>36. INSERT ... SELECTの例</span></h2><p><span>例えば、</span></p><pre><code><span>users</span></code></pre><p><span>の中から20歳以上のユーザーを、</span></p><pre><code><span>adult_users</span></code></pre><p><span>に登録するとする。</span></p><pre><code><span>INSERT INTO adult_users (
    user_id,
    name
)
SELECT
    id,
    name
FROM users
WHERE age &gt;= 20;</span></code></pre><p><span>この場合、</span></p><pre><code><span>SELECTの結果
↓
INSERTされる</span></code></pre><p><span>という動作になる。</span></p><div><hr></div><h2><span>37. 集計結果をINSERTする</span></h2><p><span>例えば、都道府県ごとのユーザー数を集計して別テーブルに保存する場合、</span></p><pre><code><span>INSERT INTO prefecture_statistics (
    prefecture,
    user_count
)
SELECT
    prefecture,
    COUNT(*)
FROM users
GROUP BY prefecture;</span></code></pre><p><span>と書ける。</span></p><p><span>つまり、</span></p><pre><code><span>SELECT
↓
集計
↓
その結果をINSERT</span></code></pre><p><span>という処理である。</span></p><div><hr></div><h2><span>38. VALUES内で副問い合わせを使う</span></h2><p><code><span>VALUES</span></code><span> の中に副問い合わせを利用する方法もある。</span></p><p><span>例えば、</span></p><pre><code><span>INSERT INTO statistics (
    user_count
)
VALUES (
    (
        SELECT COUNT(*)
        FROM users
    )
);</span></code></pre><p><span>この場合、</span></p><pre><code><span>SELECT COUNT(*)
FROM users</span></code></pre><p><span>の結果を </span><code><span>user_count</span></code><span> に登録する。</span></p><p><span>ただし、複数行を登録する場合は </span><code><span>INSERT ... SELECT</span></code><span> の方が分かりやすい場合が多い。</span></p><div><hr></div><h2><span>39. JOINと副問い合わせ</span></h2><p><span>同じ処理をJOINと副問い合わせのどちらでも書ける場合がある。</span></p><p><span>例えば、</span></p><blockquote><p><span>注文したことがあるユーザー</span></p></blockquote><p><span>を取得する場合。</span></p><h3><span>JOIN</span></h3><pre><code><span>SELECT DISTINCT
    u.*
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id;</span></code></pre><h3><span>EXISTS</span></h3><pre><code><span>SELECT *
FROM users u
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = u.id
);</span></code></pre><p><span>どちらでも目的を達成できる。</span></p><p><span>ただし、SQLの意味やDBの最適化によって適した方法が異なる。</span></p><div><hr></div><h2><span>40. JOINを使う場面</span></h2><p><span>JOINは主に、</span></p><blockquote><p><span>複数テーブルの列を1つの結果に表示したい</span></p></blockquote><p><span>場合に向いている。</span></p><p><span>例えば、</span></p><pre><code><span>ユーザー名
商品名
注文数</span></code></pre><p><span>を同時に表示したい場合：</span></p><pre><code><span>SELECT
    u.name,
    p.name AS product_name,
    o.quantity
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id
INNER JOIN products p
    ON o.product_id = p.id;</span></code></pre><div><hr></div><h2><span>41. 副問い合わせを使う場面</span></h2><p><span>副問い合わせは、</span></p><blockquote><p><span>ある検索結果を条件として別の検索をしたい</span></p></blockquote><p><span>場合に理解しやすい。</span></p><p><span>例えば、</span></p><pre><code><span>平均より高い
最大値と同じ
あるデータが存在する
別の検索結果に含まれる</span></code></pre><p><span>といった条件で使われる。</span></p><p><span>例：</span></p><pre><code><span>SELECT *
FROM products
WHERE price &gt; (
    SELECT AVG(price)
    FROM products
);</span></code></pre><div><hr></div><h2><span>42. JOINと副問い合わせの考え方</span></h2><h3><span>JOIN</span></h3><pre><code><span>テーブルA
+
テーブルB
↓
1つの検索結果にする</span></code></pre><h3><span>副問い合わせ</span></h3><pre><code><span>SQL
↓
結果を作る
↓
その結果を
別のSQLで利用する</span></code></pre><div><hr></div><h2><span>43. JOINで注意する点</span></h2><p><span>JOINでは結合条件が非常に重要である。</span></p><p><span>例えば、</span></p><pre><code><span>SELECT *
FROM users
JOIN orders;</span></code></pre><p><span>のように適切な条件なしで結合すると、非常に多くの組み合わせが生成される場合がある。</span></p><p><span>通常は、</span></p><pre><code><span>ON users.id = orders.user_id</span></code></pre><p><span>のような結合条件を指定する。</span></p><div><hr></div><h2><span>44. 1対多の結合</span></h2><p><span>JOINでは、1つの行が複数行になることがある。</span></p><p><span>例えば、</span></p><pre><code><span>山田

注文1
注文2
注文3</span></code></pre><p><span>の場合、</span></p><pre><code><span>SELECT
    u.name,
    o.product
FROM users u
JOIN orders o
    ON u.id = o.user_id;</span></code></pre><p><span>結果は、</span></p><pre><code><span>山田 注文1
山田 注文2
山田 注文3</span></code></pre><p><span>となる。</span></p><p><span>JOINしたから重複したのではなく、</span></p><blockquote><p><span>山田に対応する注文が3件存在する</span></p></blockquote><p><span>ため3行になっている。</span></p><div><hr></div><h2><span>45. JOINとNULL</span></h2><p><span>外部結合では、対応データが存在しない部分に </span><code><span>NULL</span></code><span> が入る。</span></p><pre><code><span>SELECT
    u.name,
    o.product
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id;</span></code></pre><p><span>注文がない場合：</span></p><pre><code><span>鈴木 | NULL</span></code></pre><p><span>となる。</span></p><p><span>この性質を利用して、</span></p><pre><code><span>WHERE o.id IS NULL</span></code></pre><p><span>とすると、</span></p><blockquote><p><span>対応するデータが存在しないもの</span></p></blockquote><p><span>を検索できる。</span></p><div><hr></div><h2><span>46. 結合のまとめ</span></h2><pre><code><span>INNER JOIN
↓
両方に存在するもの

LEFT JOIN
↓
左側は全部残す

RIGHT JOIN
↓
右側は全部残す

FULL OUTER JOIN
↓
左右両方を全部残す

SELF JOIN
↓
同じテーブル同士を結合</span></code></pre><div><hr></div><h2><span>47. 副問い合わせのまとめ</span></h2><pre><code><span>副問い合わせ
↓
SQLの中にSELECTを書く

WHEREの副問い合わせ
↓
検索条件に使う

SELECTの副問い合わせ
↓
表示する値を求める

FROMの副問い合わせ
↓
インラインビュー

相関副問い合わせ
↓
外側の行を参照する

INSERT ... SELECT
↓
SELECT結果を登録する</span></code></pre><div><hr></div><h2><span>48. 最低限覚えておきたいSQL</span></h2><h3><span>INNER JOIN</span></h3><pre><code><span>SELECT
    u.name,
    o.product
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id;</span></code></pre><h3><span>LEFT JOIN</span></h3><pre><code><span>SELECT
    u.name,
    o.product
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id;</span></code></pre><h3><span>自己結合</span></h3><pre><code><span>SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.id;</span></code></pre><h3><span>通常の副問い合わせ</span></h3><pre><code><span>SELECT *
FROM users
WHERE age &gt; (
    SELECT AVG(age)
    FROM users
);</span></code></pre><h3><span>相関副問い合わせ</span></h3><pre><code><span>SELECT *
FROM users u
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = u.id
);</span></code></pre><h3><span>インラインビュー</span></h3><pre><code><span>SELECT *
FROM (
    SELECT
        prefecture,
        COUNT(*) AS user_count
    FROM users
    GROUP BY prefecture
) AS summary
WHERE user_count &gt;= 10;</span></code></pre><h3><span>副問い合わせを利用したINSERT</span></h3><pre><code><span>INSERT INTO adult_users (
    user_id,
    name
)
SELECT
    id,
    name
FROM users
WHERE age &gt;= 20;</span></code></pre><div><hr></div><h2><span>49. 全体のイメージ</span></h2><p><span>表の結合は、</span></p><pre><code><span>複数のテーブル
↓
関連する列でつなぐ
↓
1つの検索結果として扱う</span></code></pre><p><span>仕組みである。</span></p><p><span>副問い合わせは、</span></p><pre><code><span>あるSELECTを実行
↓
その結果を
↓
別のSQLで利用する</span></code></pre><p><span>仕組みである。</span></p><p><span>JOINと副問い合わせを理解すると、複数テーブルを扱うSQLや複雑な検索条件をかなり柔軟に書けるようになる。</span></p></body></html><!--EndFragment-->
</body>
</html>