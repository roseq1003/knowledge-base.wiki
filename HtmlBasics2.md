[Home](Home) › [HTML](HTML-Index)

# HTML/CSS初心者メモ：`div`・`span`・`small`・CSSセレクタ

## 1. `div` と `span` は何が違うのか

`div` と `span` は、どちらも「HTMLの要素をまとめるための箱」。

ただし、想定されている使い方が違う。

### `div`

`div` は、比較的大きなまとまりを作るために使う。

```html
<div>
    <h2>登録機器数</h2>
    <p>5台</p>
</div>
```

イメージとしては、

```text
┌─────────────┐
│ 登録機器数    │
│ 5台          │
└─────────────┘
```

のように、「複数の要素をひとまとまりにする箱」。

カード、画面の一部分、レイアウトなどでよく使う。

---

### `span`

`span` は、文章や要素の中の「一部分だけ」を囲うためによく使う。

```html
<p>登録機器数は <span>5台</span> です。</p>
```

たとえば、

```html
<p>5 <span>台</span></p>
```

と書いておけば、CSSで「台」だけ小さくすることもできる。

```css
.card p {
    font-size: 32px;
}

.card p span {
    font-size: 14px;
}
```

表示イメージ：

```text
5 台
↑ ↑
大 小
```

ざっくり覚えるなら、

```text
div  = 大きめの箱
span = 小さめの部分指定
```

でOK。

---

## 2. `small` はCSSで文字を小さくするだけじゃダメなのか

見た目だけなら、CSSで小さくしても問題ない。

例えば、

```html
<p class="description">登録済み機器の合計</p>
```

```css
.description {
    font-size: 12px;
}
```

でも文字は小さくできる。

ただし、HTMLは「見た目」だけでなく、

> その文章や要素が何を意味しているか

も表現する。

`small` は、

> 補足情報、注釈、細かい説明

という意味を持つHTMLタグ。

```html
<small>登録済み機器の合計</small>
```

と書くことで、

「これはメインの情報ではなく、補足情報なんだな」

ということがHTMLだけ見ても分かる。

---

## 3. HTMLとCSSの役割

ざっくり、

```text
HTML = 意味・構造
CSS  = 見た目
```

という役割分担になっている。

例えば、

```html
<h1>機器メンテナンス管理</h1>
```

なら、

「これは一番大きな見出し」

という意味をHTML側で表現する。

見た目だけなら、

```html
<div class="big-text">機器メンテナンス管理</div>
```

でも作れる。

でも、

```html
<h1>機器メンテナンス管理</h1>
```

のほうが、

「これはページのメインタイトル」

という意味が明確。

同じように、

```html
<small>補足情報</small>
```

も、単に文字を小さくするためだけではなく、

「これは補足情報」

という意味を持っている。

---

# 4. CSSの基本的な読み方

CSSは基本的に、

```css
誰に {
    何を: どうする;
}
```

という形。

例えば、

```css
p {
    color: red;
}
```

なら、

```text
誰に？
→ pタグ

何を？
→ color（文字色）

どうする？
→ red（赤色）
```

つまり、

> すべての`p`タグの文字を赤くする

という意味。

---

# 5. CSSの「セレクタ」

CSSの、

```css
p
```

や、

```css
.warning
```

の部分を**セレクタ**と呼ぶ。

セレクタとは、

> CSSをどのHTML要素に適用するか指定するもの

---

## タグを直接指定する

```css
p {
    color: red;
}
```

これは、

> すべての`p`タグ

を指定する。

HTML：

```html
<p>こんにちは</p>
<p>さようなら</p>
```

両方とも赤くなる。

---

## classを指定する

HTML：

```html
<div class="warning">
```

CSS：

```css
.warning {
    background: pink;
}
```

`.` は、

> classを指定します

という意味。

つまり、

```css
.warning
```

は、

```html
class="warning"
```

が付いた要素を探す。

---

## idを指定する

HTML：

```html
<section id="overdue">
```

CSS：

```css
#overdue {
    background: pink;
}
```

`#` は、

> idを指定します

という意味。

まとめると、

```text
HTML                    CSS

<p>                     p

class="warning"     →   .warning

id="overdue"        →   #overdue
```

---

# 6. `.warning p` の意味

例えばCSSに、

```css
.warning p {
    color: red;
}
```

と書いてあるとする。

これは、

> `warning`クラスの中にある`p`タグ

という意味。

HTML：

```html
<div class="warning">
    <h3>期限超過</h3>
    <p>3件</p>
    <small>確認してください</small>
</div>
```

この場合、

```html
<p>3件</p>
```

だけが赤くなる。

つまり、

```text
.warning
   ↓ 中にある
p
```

という指定。

---

## `.warning`だけなら？

```css
.warning {
    background: pink;
}
```

これは、

> `warning`クラスが付いている要素そのもの

を指定する。

```html
<div class="warning">
```

この`div`全体が対象になる。

---

# 7. `.overdue-date` の意味

HTML：

```html
<td class="overdue-date">2026-09-10</td>
```

CSS：

```css
.overdue-date {
    color: red;
}
```

これは、

> `overdue-date`クラスが付いている要素

を赤文字にする。

今回なら、

```text
2026-09-10
```

の日付部分が赤くなる。

---

# 8. このCSSはどういう意味か

今回のコード：

```css
.warning p,
.overdue-date {
    color: #ad2424;
}
```

分解すると、

```css
.warning p
```

は、

> `warning`クラスの中にある`p`

そして、

```css
.overdue-date
```

は、

> `overdue-date`クラスが付いた要素

という意味。

---

## `,` の意味

CSSのカンマは、

> 両方に同じCSSを適用する

という意味。

つまり、

```css
.warning p,
.overdue-date {
    color: #ad2424;
}
```

は、実質、

```css
.warning p {
    color: #ad2424;
}

.overdue-date {
    color: #ad2424;
}
```

と同じ。

同じ処理を2回書くのが面倒なのでまとめている。

日本語にすると、

> `warning`の中の`p`と、
> `overdue-date`クラスが付いた要素の文字色を、
> `#ad2424`にする

という意味。

---

# 9. `#ad2424` は何なのか

これは色の指定。

「16進数カラーコード」と呼ばれる。

例えば、

```text
#000000 → 黒

#ffffff → 白

#ff0000 → 赤

#ad2424 → 暗めの赤
```

今回、

```css
color: #ad2424;
```

なので、

> 文字色を暗めの赤にする

という意味。

---

# 10. スペースとカンマは意味が全然違う

ここはかなり重要。

## スペース

```css
.warning p
```

これは、

> `warning`の中の`p`

という意味。

```text
.warning
   ↓
   p
```

---

## カンマ

```css
.warning,
.overdue-date
```

これは、

> `warning`と`overdue-date`の両方

という意味。

```text
.warning

または

.overdue-date
```

---

つまり、

```text
スペース = 中にあるものを指定

カンマ = 複数の対象をまとめて指定
```

---

# 11. `.warning p` と `.warningp` は別物

これは注意。

```css
.warning p
```

は、

> `warning`クラスの中の`p`

一方、

```css
.warningp
```

は、

> `warningp`という名前のclass

になる。

スペースがあるかどうかで意味が変わる。

---

# 12. `.card p span` はどう読むのか

例えばHTMLが、

```html
<div class="card">
    <h3>登録機器数</h3>

    <p>
        5
        <span>台</span>
    </p>
</div>
```

だとする。

構造としては、

```text
.card
 └─ p
     └─ span
```

となっている。

CSS：

```css
.card p span {
    font-size: 14px;
}
```

は、

> `card`クラスの中にある`p`の中にある`span`

という意味。

今回だと、

```html
<span>台</span>
```

だけを指定できる。

---

# 13. 今回の実際のコードで見る

HTML：

```html
<div class="card warning">
    <h3>期限超過</h3>
    <p>2 <span>件</span></p>
    <small>予定日を過ぎた未実施の項目</small>
</div>
```

さらに、

```html
<td class="overdue-date">
    2026-09-10
</td>
```

CSS：

```css
.warning p,
.overdue-date {
    color: #ad2424;
}
```

なので、

```text
期限超過

2件
↑
赤っぽい色


2026-09-10
↑
これも赤っぽい色
```

となる。

---

# 14. `class="card warning"` は何なのか

HTMLでは、1つの要素に複数のclassを付けられる。

```html
<div class="card warning">
```

これは、

```text
card
warning
```

という2つのclassを持っている。

CSSが、

```css
.card {
    padding: 20px;
}

.warning {
    background: pink;
}
```

なら、

```html
<div class="card warning">
```

には、

```text
cardの設定
+
warningの設定
```

の両方が適用される。

---

# 15. 覚えておきたい基本ルール

まずはこれだけ覚えればかなり読める。

```text
HTML                   CSS

<p>                    p

class="card"           .card

id="dashboard"         #dashboard
```

そして、

```text
.card p

→ cardの中にあるp
```

```text
.card p span

→ cardの中のpの中のspan
```

```text
.card,
.warning

→ cardとwarningの両方
```

---

# 16. 超ざっくりまとめ

## `div`

大きなまとまりを作る箱。

```html
<div>
    ...
</div>
```

---

## `span`

文章や要素の一部分を囲う箱。

```html
<p>5 <span>台</span></p>
```

---

## `small`

「補足情報」という意味を持つタグ。

```html
<small>登録済み機器の合計</small>
```

単純に文字を小さくするだけならCSSでも可能。

ただしHTMLでは、できるだけ

```text
HTML = 意味・構造

CSS = 見た目
```

を分けて考える。

---

## `.warning`

```css
.warning
```

は、

```html
class="warning"
```

を指定する。

---

## `#overdue`

```css
#overdue
```

は、

```html
id="overdue"
```

を指定する。

---

## `.warning p`

```css
.warning p
```

は、

> `warning`クラスの中にある`p`

---

## カンマ

```css
.warning p,
.overdue-date
```

は、

> `.warning p`と`.overdue-date`の両方

---

## `{ }`

```css
.warning {
    color: red;
}
```

は、

```text
.warningに対して

文字色を

赤にする
```

という意味。

CSSは基本的に、

```css
誰に {
    何を: どうする;
}
```

と読めばOK。


---

[HTMLの目次](HTML-Index) | [HTMLの実践](HTML-Index#実践)
