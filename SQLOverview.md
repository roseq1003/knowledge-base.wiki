# SQL概要

## 学習目次

- [① データの検索](SerchMethod)
- [② データの操作](DataOperation)
- [③ 表の結合と副問い合わせ](TableMerge)
- [④ 代表的な関数](SQL-Functions)

---

1. SQLって何？

SQL（Structured Query Language） は
データベースを操作する言語です。

例：

CREATE TABLE diary (
    id INTEGER,
    text TEXT
);

意味

diaryというデータを保存する箱（テーブル）を作る

SQLでできることは大きく4つだけです。

種類	意味
CREATE	作る
SELECT	読む
INSERT	追加
UPDATE / DELETE	変更 / 削除

この4つだけ覚えれば SQLの90%は理解できます。

2. データベースとは

イメージは Excelのシートです。

diary テーブル
id	date	text
1	2026-03-10	今日は良い日
2	2026-03-11	雨だった

Excelとの対応

Excel	DB
シート	テーブル
行	レコード
列	カラム
3. SQLiteとは

あなたのコードに出ている

sqlite3

これは SQLiteというDBです。

特徴

ファイル1個だけ

サーバー不要

軽い

Pythonと相性良い

例えば

lifelog.db

この 1ファイルに全部のデータが入ります。

4. あなたのコードで何をしているか

この部分

with open(ROOT / "src" / "diary_gpt" / "sql" / "schema.sql") as f:
    db.executescript(f.read())

ここで

schema.sql

を実行しています。

つまり

テーブルを作るSQL

が書いてある。

5. schema.sqlとは

普通はこういう内容です。

CREATE TABLE diary (
    id INTEGER PRIMARY KEY,
    date TEXT,
    content TEXT
);

意味を解説します。

6. CREATE TABLE
CREATE TABLE diary

意味

diaryという名前のテーブルを作る

Excelでいう

新しいシートを作る
7. カラム定義
id INTEGER PRIMARY KEY

意味

idという列
型は整数
主キー
型とは
型	意味
INTEGER	数字
TEXT	文字
REAL	小数

例

date TEXT

日付を文字として保存

8. PRIMARY KEY
id INTEGER PRIMARY KEY

これは

データのID

例

id	text
1	hello
2	world

特徴

重複しない

自動で増えることが多い

9. データ追加

SQLでデータを追加

INSERT INTO diary (date, content)
VALUES ("2026-03-10", "今日は晴れ");

結果

id	date	content
1	2026-03-10	今日は晴れ
10. データ取得
SELECT * FROM diary;

意味

全部取得

結果

id	date	content
1	2026-03-10	今日は晴れ
11. PythonからSQLを実行

Pythonではこう書きます。

db.execute("""
INSERT INTO diary (date, content)
VALUES (?, ?)
""", ("2026-03-10", "今日は晴れ"))

? は

SQLインジェクション防止のためのプレースホルダ

12. executescript()

あなたのコード

db.executescript(f.read())

これは

SQLファイルを全部実行

例

schema.sql

CREATE TABLE diary (
    id INTEGER PRIMARY KEY,
    date TEXT,
    content TEXT
);

CREATE TABLE tags (
    id INTEGER PRIMARY KEY,
    name TEXT
);

これを 一気に実行します。

13. commit()
db.commit()

意味

保存

Excelでいう

保存ボタン
14. close()
db.close()

意味

データベースを閉じる
15. このコードの役割（重要）

あなたのコードは

DB初期化スクリプト

つまり

python init_db.py

すると

lifelog.db

が作られ

テーブル

が作られます。

16. AI日記アプリの場合

例えばこのテーブル

CREATE TABLE diary (
    id INTEGER PRIMARY KEY,
    date TEXT,
    text TEXT,
    mood TEXT
);

データ

id	date	text	mood
1	2026-03-10	今日は楽しかった	happy

AIはこれを読みます。

17. SQLを覚える最短ルート

覚えるのはこれだけでOK

作る
CREATE TABLE
追加
INSERT
読む
SELECT
更新
UPDATE
削除
DELETE
もしよかったら次これ解説できます👇

あなたのコードは実は かなり良い設計です。

説明できること

schema.sql設計（プロの書き方）

SQLiteのテーブル設計

AI日記アプリのDB構造

SQL × Python の実践パターン

特に

「AI日記アプリのDB設計」

はかなり面白いので
希望あれば 実際のプロ設計例を作ります。🚀