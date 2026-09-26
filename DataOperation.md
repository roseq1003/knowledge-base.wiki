<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>SQL 更新処理・トランザクションの基礎</span></h1><h2><span>1. INSERT</span></h2><h3><span>役割</span></h3><p><code><span>INSERT</span></code><span> は、テーブルに</span><strong><span>新しいデータを追加する</span></strong><span>ための命令である。</span></p><p><span>基本形は次のとおりである。</span></p><pre><code><span>INSERT INTO テーブル名 (
    列名1,
    列名2,
    列名3
)
VALUES (
    値1,
    値2,
    値3
);</span></code></pre><p><span>例えば </span><code><span>users</span></code><span> テーブルに新しいユーザーを登録する場合は次のように書く。</span></p><pre><code><span>INSERT INTO users (
    name,
    age,
    prefecture
)
VALUES (
    '山田太郎',
    25,
    '東京都'
);</span></code></pre><p><span>このSQLでは、</span></p><ul><li><p><code><span>name</span></code><span> に </span><code><span>山田太郎</span></code></p></li><li><p><code><span>age</span></code><span> に </span><code><span>25</span></code></p></li><li><p><code><span>prefecture</span></code><span> に </span><code><span>東京都</span></code></p></li></ul><p><span>を登録している。</span></p><div><hr></div><h2><span>2. 複数行をINSERTする</span></h2><p><span>複数のデータを一度に追加できるDBも多い。</span></p><pre><code><span>INSERT INTO users (
    name,
    age,
    prefecture
)
VALUES
    ('山田太郎', 25, '東京都'),
    ('佐藤花子', 30, '大阪府'),
    ('鈴木一郎', 22, '福岡県');</span></code></pre><p><span>複数件をまとめて登録したい場合に使う。</span></p><div><hr></div><h2><span>3. INSERTで列を省略する場合</span></h2><p><span>テーブルの列すべてに値を入れる場合、DBによっては列名を省略できる。</span></p><pre><code><span>INSERT INTO users
VALUES (
    1,
    '山田太郎',
    25,
    '東京都'
);</span></code></pre><p><span>ただし、この書き方はテーブルの列順に依存する。</span></p><p><span>そのため、実務では次のように</span><strong><span>列名を明示する方が安全である</span></strong><span>。</span></p><pre><code><span>INSERT INTO users (
    id,
    name,
    age,
    prefecture
)
VALUES (
    1,
    '山田太郎',
    25,
    '東京都'
);</span></code></pre><div><hr></div><h1><span>4. UPDATE</span></h1><h2><span>役割</span></h2><p><code><span>UPDATE</span></code><span> は、すでに存在するデータを</span><strong><span>更新する</span></strong><span>ための命令である。</span></p><p><span>基本形は次のとおりである。</span></p><pre><code><span>UPDATE テーブル名
SET 列名 = 値
WHERE 条件;</span></code></pre><p><span>例えば、IDが1のユーザーの年齢を26歳に変更する場合は次のように書く。</span></p><pre><code><span>UPDATE users
SET age = 26
WHERE id = 1;</span></code></pre><div><hr></div><h2><span>5. 複数の列をUPDATEする</span></h2><p><span>複数の列を同時に変更することもできる。</span></p><pre><code><span>UPDATE users
SET
    age = 26,
    prefecture = '神奈川県'
WHERE id = 1;</span></code></pre><p><span>この場合、</span></p><ul><li><p><code><span>age</span></code></p></li><li><p><code><span>prefecture</span></code></p></li></ul><p><span>の2つを同時に変更している。</span></p><div><hr></div><h2><span>6. UPDATEとWHEREの注意</span></h2><p><code><span>UPDATE</span></code><span> では </span><code><span>WHERE</span></code><span> が非常に重要である。</span></p><p><span>例えば次のSQLを書く。</span></p><pre><code><span>UPDATE users
SET age = 30;</span></code></pre><p><span>この場合、</span><code><span>WHERE</span></code><span> がないため、</span></p><blockquote><p><span>usersテーブルのすべての行のageが30になる</span></p></blockquote><p><span>可能性がある。</span></p><p><span>そのため、更新前には次のように </span><code><span>SELECT</span></code><span> で対象を確認することが重要である。</span></p><pre><code><span>SELECT *
FROM users
WHERE id = 1;</span></code></pre><p><span>対象が正しいことを確認してから、</span></p><pre><code><span>UPDATE users
SET age = 26
WHERE id = 1;</span></code></pre><p><span>を実行すると安全である。</span></p><div><hr></div><h1><span>7. DELETE</span></h1><h2><span>役割</span></h2><p><code><span>DELETE</span></code><span> は、テーブルから</span><strong><span>行を削除する</span></strong><span>ための命令である。</span></p><p><span>基本形は次のとおりである。</span></p><pre><code><span>DELETE FROM テーブル名
WHERE 条件;</span></code></pre><p><span>例えばIDが1のユーザーを削除する場合は次のように書く。</span></p><pre><code><span>DELETE FROM users
WHERE id = 1;</span></code></pre><div><hr></div><h2><span>8. DELETEとWHEREの注意</span></h2><p><code><span>DELETE</span></code><span> でも </span><code><span>WHERE</span></code><span> は非常に重要である。</span></p><p><span>次のSQLを書くと、</span></p><pre><code><span>DELETE FROM users;</span></code></pre><p><code><span>users</span></code><span> テーブルのすべての行が削除される。</span></p><p><span>そのため削除前には、</span></p><pre><code><span>SELECT *
FROM users
WHERE id = 1;</span></code></pre><p><span>で対象を確認してから、</span></p><pre><code><span>DELETE FROM users
WHERE id = 1;</span></code></pre><p><span>を実行する方が安全である。</span></p><div><hr></div><h1><span>9. INSERT・UPDATE・DELETEの違い</span></h1>
命令 | 役割
-- | --
INSERT | 新しいデータを追加する
UPDATE | 既存のデータを変更する
DELETE | 既存のデータを削除する

<div><hr></div><h1><span>18. Atomicity ― 原子性</span></h1><p><span>原子性とは、</span></p><blockquote><p><span>一連の処理は全部成功するか、全部失敗するかのどちらかになる</span></p></blockquote><p><span>という性質である。</span></p><p><span>例えば銀行振込では、</span></p><pre><code><span>Aさんから1万円減らす</span></code></pre><p><span>だけ成功して、</span></p><pre><code><span>Bさんに1万円増やす</span></code></pre><p><span>が失敗してはならない。</span></p><p><span>そのため、</span></p><pre><code><span>全部成功</span></code></pre><p><span>または、</span></p><pre><code><span>全部取り消し</span></code></pre><p><span>となる必要がある。</span></p><p><span>これが原子性である。</span></p><div><hr></div><h1><span>19. Consistency ― 一貫性</span></h1><p><span>一貫性とは、</span></p><blockquote><p><span>トランザクションの前後で、データベースのルールが守られている</span></p></blockquote><p><span>という性質である。</span></p><p><span>例えば、</span></p><pre><code><span>在庫数は0以上</span></code></pre><p><span>というルールがあるとする。</span></p><p><span>在庫が1個しかないのに、</span></p><pre><code><span>stock = -1</span></code></pre><p><span>になるような処理は、正しい状態とはいえない。</span></p><p><span>トランザクション後もデータベースの整合性や制約が維持されることを一貫性という。</span></p><div><hr></div><h1><span>20. Isolation ― 独立性・分離性</span></h1><p><span>独立性とは、</span></p><blockquote><p><span>複数のトランザクションが同時に動いても、お互いの処理が不正に影響しない</span></p></blockquote><p><span>という性質である。</span></p><p><span>例えば、</span></p><pre><code><span>ユーザーA
在庫を1個購入

ユーザーB
同じ在庫を1個購入</span></code></pre><p><span>という処理が同時に行われる場合を考える。</span></p><p><span>在庫が1個しかない場合、両者が同時に購入できると、</span></p><pre><code><span>stock = -1</span></code></pre><p><span>のような問題が起こる可能性がある。</span></p><p><span>このような問題を防ぐために、DBはトランザクションを適切に分離して処理する。</span></p><div><hr></div><h1><span>21. Durability ― 永続性</span></h1><p><span>永続性とは、</span></p><blockquote><p><span>COMMITされたデータは、その後障害が発生しても失われない</span></p></blockquote><p><span>という性質である。</span></p><p><span>例えば、</span></p><pre><code><span>COMMIT;</span></code></pre><p><span>した直後にサーバーが停止した場合でも、正常にコミットされたデータは保存されている必要がある。</span></p><p><span>これが永続性である。</span></p><div><hr></div><h1><span>22. ACID特性まとめ</span></h1><pre><code><span>A：Atomicity
全部成功するか
全部失敗するか

C：Consistency
データのルールを守る

I：Isolation
同時処理がお互いに悪影響を与えない

D：Durability
確定したデータを失わない</span></code></pre><div><hr></div><h1><span>23. ロック</span></h1><h2><span>概念</span></h2><p><span>ロックとは、</span></p><blockquote><p><span>複数の処理が同じデータを同時に変更して問題が起きないように制御する仕組み</span></p></blockquote><p><span>である。</span></p><p><span>例えば商品の在庫が1個あるとする。</span></p><pre><code><span>stock = 1</span></code></pre><p><span>ユーザーAとユーザーBが同時に購入しようとすると、</span></p><pre><code><span>Aがstock = 1を確認

Bもstock = 1を確認</span></code></pre><p><span>となる可能性がある。</span></p><p><span>その後、</span></p><pre><code><span>Aが購入
Bも購入</span></code></pre><p><span>すると、在庫が足りないのに2人とも購入できる可能性がある。</span></p><p><span>ロックは、このような同時更新による問題を防ぐために使われる。</span></p><div><hr></div><h1><span>24. 排他ロック</span></h1><p><span>排他ロックは、</span></p><blockquote><p><span>他の処理による更新を禁止するロック</span></p></blockquote><p><span>である。</span></p><p><span>英語では </span><strong><span>Exclusive Lock</span></strong><span> と呼ぶ。</span></p><p><span>例えば、ある行を更新している間、</span></p><pre><code><span>トランザクションA
↓
商品データを更新中
↓
ロック</span></code></pre><p><span>となる。</span></p><p><span>この間、別のトランザクションBは同じデータの更新を待つことになる。</span></p><div><hr></div><h1><span>25. 共有ロック</span></h1><p><span>共有ロックは、</span></p><blockquote><p><span>主に読み取り時に利用されるロック</span></p></blockquote><p><span>である。</span></p><p><span>英語では </span><strong><span>Shared Lock</span></strong><span> と呼ぶ。</span></p><p><span>複数の処理が同時に読むことは許可するが、更新との競合を制御するために使われる。</span></p><p><span>ただし、ロックの具体的な動作はDB製品やトランザクション分離レベルによって異なる。</span></p><div><hr></div><h1><span>26. SELECT FOR UPDATE</span></h1><p><span>更新予定の行を明示的にロックする場合、DBによっては </span><code><span>SELECT ... FOR UPDATE</span></code><span> を使う。</span></p><p><span>例えば、</span></p><pre><code><span>BEGIN;

SELECT *
FROM products
WHERE id = 10
FOR UPDATE;</span></code></pre><p><span>この行をロックしたうえで、</span></p><pre><code><span>UPDATE products
SET stock = stock - 1
WHERE id = 10;

COMMIT;</span></code></pre><p><span>とする。</span></p><p><span>これにより、同じ商品の在庫を他の処理が同時に更新することを防ぎやすくなる。</span></p><div><hr></div><h1><span>27. デッドロック</span></h1><p><span>ロックを使うと、</span><strong><span>デッドロック</span></strong><span>という問題が発生する場合がある。</span></p><p><span>例えば、</span></p><pre><code><span>トランザクションA
商品1をロック
↓
商品2を待つ</span></code></pre><p><span>一方で、</span></p><pre><code><span>トランザクションB
商品2をロック
↓
商品1を待つ</span></code></pre><p><span>となる。</span></p><p><span>すると、</span></p><pre><code><span>AはBを待つ

BはAを待つ</span></code></pre><p><span>状態になり、どちらも進めなくなる。</span></p><p><span>これがデッドロックである。</span></p><p><span>多くのDBではデッドロックを検出すると、一方のトランザクションを強制的に失敗させて解消する。</span></p><div><hr></div><h1><span>28. ロックの考え方</span></h1><p><span>ロックは安全性を高める一方で、長時間ロックすると別の処理が待たされる。</span></p><p><span>そのため、</span></p><pre><code><span>トランザクション開始
↓
必要な処理を行う
↓
なるべく早くCOMMIT</span></code></pre><p><span>という考え方が重要である。</span></p><p><span>不要に長いトランザクションは避けるべきである。</span></p><div><hr></div><h1><span>29. SAVEPOINT</span></h1><p><span>DBによっては </span><code><span>SAVEPOINT</span></code><span> を使って、トランザクションの途中に戻る地点を作ることができる。</span></p><pre><code><span>BEGIN;

UPDATE users
SET age = 30
WHERE id = 1;

SAVEPOINT point1;

UPDATE users
SET prefecture = '東京都'
WHERE id = 1;</span></code></pre><p><span>後半だけ取り消したい場合、</span></p><pre><code><span>ROLLBACK TO point1;</span></code></pre><p><span>とする。</span></p><p><span>その後、</span></p><pre><code><span>COMMIT;</span></code></pre><p><span>することができる。</span></p><div><hr></div><h1><span>30. 自動コミット</span></h1><p><span>DBやSQLクライアントによっては、SQLを1つ実行するたびに自動で </span><code><span>COMMIT</span></code><span> される場合がある。</span></p><p><span>これを </span><strong><span>オートコミット（Auto Commit）</span></strong><span> と呼ぶ。</span></p><p><span>例えば、</span></p><pre><code><span>UPDATE users
SET age = 30
WHERE id = 1;</span></code></pre><p><span>を実行した直後に自動コミットされる設定の場合、その変更はすぐに確定する。</span></p><p><span>この場合、あとから、</span></p><pre><code><span>ROLLBACK;</span></code></pre><p><span>しても元に戻せない。</span></p><p><span>そのため、UPDATEやDELETEを実行する際には、オートコミットの設定を把握しておくことが重要である。</span></p><div><hr></div><h1><span>31. 更新処理で安全に作業する流れ</span></h1><p><span>UPDATEやDELETEを実行するときは、次の流れを意識すると安全である。</span></p><pre><code><span>① SELECTで対象を確認

② トランザクション開始

③ UPDATEまたはDELETEを実行

④ 結果を確認

⑤ 問題なければCOMMIT

⑥ 問題があればROLLBACK</span></code></pre><p><span>例：</span></p><pre><code><span>SELECT *
FROM users
WHERE id = 10;</span></code></pre><p><span>対象が正しいことを確認する。</span></p><pre><code><span>BEGIN;</span></code></pre><p><span>更新する。</span></p><pre><code><span>UPDATE users
SET age = 35
WHERE id = 10;</span></code></pre><p><span>問題がなければ、</span></p><pre><code><span>COMMIT;</span></code></pre><p><span>間違っていた場合は、</span></p><pre><code><span>ROLLBACK;</span></code></pre><p><span>する。</span></p><div><hr></div><h1><span>32. INSERT・UPDATE・DELETE・トランザクションの関係</span></h1><pre><code><span>INSERT
UPDATE
DELETE
    ↓
データを変更する命令
    ↓
トランザクションの中で実行
    ↓
成功
    ↓
COMMIT
    ↓
変更確定</span></code></pre><p><span>失敗した場合は、</span></p><pre><code><span>INSERT
UPDATE
DELETE
    ↓
エラー
    ↓
ROLLBACK
    ↓
変更取消</span></code></pre><p><span>となる。</span></p><div><hr></div><h1><span>33. 全体のまとめ</span></h1><h2><span>データ変更</span></h2><pre><code><span>INSERT
新しいデータを追加する

UPDATE
既存データを変更する

DELETE
既存データを削除する</span></code></pre><h2><span>トランザクション</span></h2><pre><code><span>BEGIN
処理開始

COMMIT
変更確定

ROLLBACK
変更取消</span></code></pre><h2><span>ACID</span></h2><pre><code><span>Atomicity
全部成功または全部失敗

Consistency
データの一貫性を守る

Isolation
同時処理を適切に分離する

Durability
確定したデータを保持する</span></code></pre><h2><span>ロック</span></h2><pre><code><span>同じデータを
複数処理が同時に変更して
問題が起きることを防ぐ</span></code></pre><div><hr></div><h1><span>34. 最低限覚えておきたいSQL</span></h1><pre><code><span>INSERT INTO users (
    name,
    age
)
VALUES (
    '山田',
    25
);</span></code></pre><pre><code><span>UPDATE users
SET age = 26
WHERE id = 1;</span></code></pre><pre><code><span>DELETE FROM users
WHERE id = 1;</span></code></pre><pre><code><span>BEGIN;

UPDATE users
SET age = 30
WHERE id = 1;

COMMIT;</span></code></pre><p><span>取り消す場合：</span></p><pre><code><span>BEGIN;

UPDATE users
SET age = 30
WHERE id = 1;

ROLLBACK;</span></code></pre><p><span>更新前に対象を確認する習慣も重要である。</span></p><pre><code><span>SELECT *
FROM users
WHERE id = 1;</span></code></pre><p><span>特に </span><code><span>UPDATE</span></code><span> と </span><code><span>DELETE</span></code><span> は、</span><code><span>WHERE</span></code><span> を付け忘れると大量のデータを書き換えたり削除したりする可能性があるため、十分に注意する必要がある。</span></p></body></html><!--EndFragment-->
</body>
</html>