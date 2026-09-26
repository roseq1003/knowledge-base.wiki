[Home](Home) › [Markdown](Markdown-Index) › [Markdownの基礎](MarkdownBasics)

# Markdown：リンクと画像

## 外部サイトへリンクする

角括弧には表示名、丸括弧には移動先を書く。

**書く内容**

~~~markdown
[GitHubのドキュメント](https://docs.github.com/)
~~~

**表示結果**

[GitHubのドキュメント](https://docs.github.com/)

「ここ」だけでなく、移動先が分かる表示名にすると探しやすい。

## 同じWikiの別ページへ移動する

このWikiでは、移動先にページ名を指定できる。

**書く内容**

~~~markdown
[SQLのデータ検索](SerchMethod)
[実践ガイド・早見表](Practice)
~~~

**表示結果**

[SQLのデータ検索](SerchMethod)
[実践ガイド・早見表](Practice)

ここで指定するのはURL末尾のページ名である。このWikiのリンクでは `.md` を付けない。リポジトリ内のREADMEからファイルへリンクする場合とは、リンク先の書き方が異なる。

## 同じページの見出しへ移動する

**書く内容**

~~~markdown
[画像の例へ移動](#画像を表示する)
~~~

**表示結果**

[画像の例へ移動](#画像を表示する)

移動先がこのページ内にある場合は `#見出しの識別子` を使う。GitHub上で見出し横のリンクアイコンからURLを取得すると確実である。見出しを変更すると識別子も変わることがある。

## 画像を表示する

リンクの先頭に `!` を付けると、移動用の文字ではなく画像が表示される。

**書く内容**

~~~markdown
![GitHubのロゴ](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
~~~

**表示結果**

![GitHubのロゴ](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

角括弧の文は画像の内容を説明する代替テキストである。自分の画像を使う場合は、画像ファイルを直接参照できるURLに差し替える。PC上の `C:\...` を書いても、他の閲覧者はその画像を取得できない。

### 幅を指定したい場合

HTMLの `img` を使う方法もある。

**書く内容**

~~~html
<img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" alt="GitHubのロゴ" width="80">
~~~

**表示結果**

<img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" alt="GitHubのロゴ" width="80">

通常のMarkdown画像記法には、共通の幅指定構文はない。HTMLの扱いは利用先に依存する。

参考：[GitHub公式のリンク・画像の記法](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)。

[前：基本の書き方](MarkdownBasics) | [次：コードとエスケープ](Markdown-Code)
