[Home](Home) › [HTML](HTML-Index)

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>HTML 基礎メモ</h1><p>FastAPIを使ったWebアプリ開発のためのHTML学習メモ。</p><p>HTMLをすべて暗記することを目的とせず、</p><ul><li><p>HTMLが何を担当するのか</p></li><li><p>基本的なページの作り方</p></li><li><p>よく使うタグ</p></li><li><p>ユーザーからの入力</p></li><li><p>FastAPIとのデータの受け渡し</p></li></ul><p>を確認できるチートシートとして使用する。</p><hr><h1>1. HTMLとは</h1><p>HTML（HyperText Markup Language）は、Webページの<strong>構造や内容を定義する言語</strong>。</p><p>基本的な役割分担は以下。</p><pre><code class="language-text">HTML        → ページの構造・入力欄・ボタン
CSS         → 見た目・レイアウト
JavaScript  → ブラウザ上での動作
FastAPI     → サーバー側の処理
SQLite      → データ保存
</code></pre><p>例えば、</p><pre><code class="language-html">&lt;h1&gt;エアコン&lt;/h1&gt;

&lt;p&gt;次回清掃日：2026/10/01&lt;/p&gt;

&lt;button&gt;清掃完了&lt;/button&gt;
</code></pre><p>と書くと、ブラウザ上には</p><pre><code class="language-text">エアコン

次回清掃日：2026/10/01

[ 清掃完了 ]
</code></pre><p>のように表示される。</p><hr><h1>2. HTMLの基本構造</h1><p>基本形。</p><pre><code class="language-html">&lt;!DOCTYPE html&gt;

&lt;html lang="ja"&gt;

&lt;head&gt;

    &lt;meta charset="UTF-8"&gt;

    &lt;meta name="viewport"
          content="width=device-width, initial-scale=1.0"&gt;

    &lt;title&gt;メンテナンス管理&lt;/title&gt;

&lt;/head&gt;

&lt;body&gt;

    &lt;h1&gt;メンテナンス管理&lt;/h1&gt;

    &lt;p&gt;家電や車のメンテナンス情報を管理します。&lt;/p&gt;

&lt;/body&gt;

&lt;/html&gt;
</code></pre><p>大きく分けると、</p><pre><code class="language-text">&lt;html&gt;

 ├─ &lt;head&gt;
 │    └─ ページ設定
 │
 └─ &lt;body&gt;
      └─ 実際に表示する内容
</code></pre><p>となる。</p><hr><h1>3. コメント</h1><p>HTML内にメモを書く。</p><pre><code class="language-html">&lt;!-- これはコメント --&gt;
</code></pre><p>ブラウザの画面には表示されない。</p><hr><h1>4. 見出し</h1><pre><code class="language-html">&lt;h1&gt;メンテナンス管理&lt;/h1&gt;

&lt;h2&gt;エアコン&lt;/h2&gt;

&lt;h3&gt;メンテナンス履歴&lt;/h3&gt;
</code></pre><p>基本的には</p><pre><code class="language-text">h1 → ページタイトル
h2 → 大項目
h3 → 小項目
</code></pre><p>というイメージ。</p><hr><h1>5. 文章</h1><pre><code class="language-html">&lt;p&gt;次回のフィルター清掃日は2026年10月1日です。&lt;/p&gt;
</code></pre><p><code inline="">p</code> は paragraph（段落）。</p><hr><h1>6. リンク</h1><p>別ページへ移動する。</p><pre><code class="language-html">&lt;a href="/assets"&gt;機器一覧&lt;/a&gt;
</code></pre><p>機器IDをURLに含めることもできる。</p><pre><code class="language-html">&lt;a href="/assets/123"&gt;エアコン詳細&lt;/a&gt;
</code></pre><p>今回のアプリでは、</p><pre><code class="language-text">/
↓
/assets
↓
/assets/123
</code></pre><p>のようなページ構成を想定する。</p><hr><h1>7. 箇条書き</h1><p>順番なし。</p><pre><code class="language-html">&lt;ul&gt;

    &lt;li&gt;エアコン&lt;/li&gt;
    &lt;li&gt;洗濯機&lt;/li&gt;
    &lt;li&gt;冷蔵庫&lt;/li&gt;

&lt;/ul&gt;
</code></pre><p>順番あり。</p><pre><code class="language-html">&lt;ol&gt;

    &lt;li&gt;フィルターを外す&lt;/li&gt;
    &lt;li&gt;水洗いする&lt;/li&gt;
    &lt;li&gt;乾燥させる&lt;/li&gt;

&lt;/ol&gt;
</code></pre><hr><h1>8. 表</h1><p>メンテナンス一覧などで使用。</p><pre><code class="language-html">&lt;table&gt;

    &lt;tr&gt;
        &lt;th&gt;機器名&lt;/th&gt;
        &lt;th&gt;作業&lt;/th&gt;
        &lt;th&gt;次回予定日&lt;/th&gt;
    &lt;/tr&gt;

    &lt;tr&gt;
        &lt;td&gt;エアコン&lt;/td&gt;
        &lt;td&gt;フィルター清掃&lt;/td&gt;
        &lt;td&gt;2026/10/01&lt;/td&gt;
    &lt;/tr&gt;

    &lt;tr&gt;
        &lt;td&gt;自動車&lt;/td&gt;
        &lt;td&gt;オイル交換&lt;/td&gt;
        &lt;td&gt;2027/02/10&lt;/td&gt;
    &lt;/tr&gt;

&lt;/table&gt;
</code></pre><p>覚え方。</p><pre><code class="language-text">table → 表全体

tr    → 行

th    → 見出しセル

td    → データセル
</code></pre><hr><h1>9. 入力欄</h1><h2>文字入力</h2><pre><code class="language-html">&lt;label for="name"&gt;機器名&lt;/label&gt;

&lt;input
    id="name"
    type="text"
    name="name"
&gt;
</code></pre><hr><h2>日付入力</h2><pre><code class="language-html">&lt;label for="purchase_date"&gt;購入日&lt;/label&gt;

&lt;input
    id="purchase_date"
    type="date"
    name="purchase_date"
&gt;
</code></pre><hr><h2>数値入力</h2><pre><code class="language-html">&lt;label for="interval"&gt;メンテナンス間隔（日）&lt;/label&gt;

&lt;input
    id="interval"
    type="number"
    name="interval"
&gt;
</code></pre><hr><h1>10. ボタン</h1><pre><code class="language-html">&lt;button type="button"&gt;
    詳細を見る
&lt;/button&gt;
</code></pre><p>フォームの内容を送信する場合は、</p><pre><code class="language-html">&lt;button type="submit"&gt;
    登録
&lt;/button&gt;
</code></pre><p>を使用する。</p><hr><h1>11. form</h1><p>ユーザーが入力した情報をサーバーへ送信する。</p><p>今回かなり重要。</p><pre><code class="language-html">&lt;form method="post" action="/assets"&gt;

    &lt;label for="name"&gt;機器名&lt;/label&gt;

    &lt;input
        id="name"
        type="text"
        name="name"
    &gt;

    &lt;label for="purchase_date"&gt;購入日&lt;/label&gt;

    &lt;input
        id="purchase_date"
        type="date"
        name="purchase_date"
    &gt;

    &lt;button type="submit"&gt;
        登録
    &lt;/button&gt;

&lt;/form&gt;
</code></pre><p>データの流れ。</p><pre><code class="language-text">ブラウザ

「エアコン」
「2026/09/21」

     ↓

&lt;form&gt;

     ↓ POST

/assets

     ↓

FastAPI

     ↓

SQLite
</code></pre><hr><h1>12. GETとPOST</h1><p>Webアプリでは頻繁に登場する。</p><h2>GET</h2><p>基本的には<strong>情報を取得する</strong>。</p><p>例：</p><pre><code class="language-text">GET /assets
</code></pre><p>意味：</p><pre><code class="language-text">機器一覧をください
</code></pre><p>FastAPIでは、</p><pre><code class="language-python">@app.get("/assets")
def assets():
    ...
</code></pre><hr><h2>POST</h2><p>基本的には<strong>情報を送信・登録する</strong>。</p><p>例：</p><pre><code class="language-text">POST /assets
</code></pre><p>意味：</p><pre><code class="language-text">この機器を登録してください
</code></pre><p>FastAPIでは、</p><pre><code class="language-python">@app.post("/assets")
def create_asset():
    ...
</code></pre><p>HTMLでは、</p><pre><code class="language-html">&lt;form method="post" action="/assets"&gt;
</code></pre><p>となる。</p><hr><h1>13. HTMLとFastAPI</h1><p>今回の構成イメージ。</p><pre><code class="language-text">ブラウザ
    │
    │ HTTP
    ↓
FastAPI
    │
    ↓
SQLite
</code></pre><p>HTMLはブラウザに表示される部分。</p><p>FastAPIは、</p><ul><li><p>HTMLを返す</p></li><li><p>入力を受け取る</p></li><li><p>SQLiteを読み書きする</p></li><li><p>次回メンテナンス日を計算する</p></li></ul><p>などを担当する。</p><hr><h1>14. Jinja2</h1><p>FastAPIからHTMLへデータを渡す場合に使用する。</p><p>例えばFastAPIから</p><pre><code class="language-text">name = "エアコン"

model_number = "ABC-123"

next_maintenance = "2026/10/01"
</code></pre><p>という情報を渡す。</p><p>HTML側では、</p><pre><code class="language-html">&lt;h1&gt;{{ asset.name }}&lt;/h1&gt;

&lt;p&gt;
    型番：
    {{ asset.model_number }}
&lt;/p&gt;

&lt;p&gt;
    次回メンテナンス：
    {{ asset.next_maintenance }}
&lt;/p&gt;
</code></pre><p>のように記述できる。</p><p>実際の表示：</p><pre><code class="language-text">エアコン

型番：ABC-123

次回メンテナンス：2026/10/01
</code></pre><hr><h1>15. 機器詳細ページの例</h1><p>今回のアプリなら、例えば以下のようなページを作る。</p><pre><code class="language-html">&lt;!DOCTYPE html&gt;

&lt;html lang="ja"&gt;

&lt;head&gt;

    &lt;meta charset="UTF-8"&gt;

    &lt;meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    &gt;

    &lt;title&gt;機器詳細&lt;/title&gt;

&lt;/head&gt;

&lt;body&gt;

    &lt;h1&gt;{{ asset.name }}&lt;/h1&gt;

    &lt;p&gt;
        型番：
        {{ asset.model_number }}
    &lt;/p&gt;

    &lt;p&gt;
        購入日：
        {{ asset.purchase_date }}
    &lt;/p&gt;

    &lt;h2&gt;次回メンテナンス&lt;/h2&gt;

    &lt;p&gt;
        {{ asset.next_maintenance }}
    &lt;/p&gt;

    &lt;form
        method="post"
        action="/assets/{{ asset.id }}/complete"
    &gt;

        &lt;button type="submit"&gt;
            メンテナンス完了
        &lt;/button&gt;

    &lt;/form&gt;

    &lt;p&gt;
        &lt;a href="/assets"&gt;
            機器一覧へ戻る
        &lt;/a&gt;
    &lt;/p&gt;

&lt;/body&gt;

&lt;/html&gt;
</code></pre><hr><h1>16. QRコードとの関係</h1><p>QRコードには機器情報そのものではなく、<strong>機器詳細ページのURL</strong>を登録する。</p><p>例：</p><pre><code class="language-text">http://SERVER/assets/123
</code></pre><p>QRコードを読み取ると、</p><pre><code class="language-text">QRコード

    ↓

/assets/123

    ↓

FastAPI

    ↓

SQLite

    ↓

機器ID 123の情報取得

    ↓

HTML表示
</code></pre><p>となる。</p><p>つまり、</p><pre><code class="language-text">通常操作

トップ
 ↓
機器一覧
 ↓
エアコン詳細


QR操作

QR
 ↓
エアコン詳細
</code></pre><p>最終的には同じHTMLページを表示する。</p><hr><h1>17. 今回よく使いそうなタグ一覧</h1>
タグ | 用途
-- | --
<html> | HTML全体
<head> | ページ設定
<body> | 表示部分
<title> | ブラウザのタイトル
<h1> | 大見出し
<h2> | 見出し
<p> | 文章
<a> | リンク
<ul> | 箇条書き
<li> | 箇条書きの項目
<table> | 表
<tr> | 表の行
<th> | 表の見出し
<td> | 表のデータ
<form> | 入力フォーム
<label> | 入力欄の説明
<input> | 入力欄
<button> | ボタン

<p>まずはこのあたりを使えれば十分。</p><hr><h1>18. 今回の役割分担</h1><pre><code class="language-text">HTML
│
├─ 機器一覧
├─ 機器詳細
├─ 登録フォーム
└─ ボタン
       │
       ↓
FastAPI
│
├─ データ取得
├─ データ登録
├─ メンテナンス完了処理
└─ 次回予定日の計算
       │
       ↓
SQLite
│
├─ 機器
├─ メンテナンス設定
└─ メンテナンス履歴
</code></pre><p>さらに通知処理は、</p><pre><code class="language-text">Windows タスクスケジューラ

        ↓

Python

        ↓

SQLite

        ↓

期限確認

        ↓

メール等で通知
</code></pre><p>としてWeb画面とは分離することもできる。</p><hr><h1>19. 最初に覚える範囲</h1><p>HTMLを全部覚える必要はない。</p><p>まずは、</p><pre><code class="language-text">1. HTMLの基本構造

2. h1 / h2 / p

3. a

4. form

5. input

6. button

7. table

8. FastAPIとのGET / POST

9. Jinja2の {{ ... }}
</code></pre><p>このあたりを理解する。</p><p>分からないタグや属性は、その都度調べる。</p><hr><h1>20. 最終的なイメージ</h1><p>今回のメンテナンス管理システムでは、</p><pre><code class="language-text">HTML
「何を表示する？」
「何を入力する？」
        │
        ↓
FastAPI
「入力された情報をどう処理する？」
        │
        ↓
SQLite
「何を保存する？」
</code></pre><p>という考え方を基本とする。</p><p>HTMLは、</p><p><strong>ユーザーとシステムの接点</strong></p><p>と考えると分かりやすい。</p></body></html><!--EndFragment-->
</body>
</html>

---

[HTMLの目次](HTML-Index) | [HTMLの実践](HTML-Index#実践)
