[Home](Home) › [Markdown](Markdown-Index) › [Markdownの基礎](MarkdownBasics)

# Markdown：表の書き方

## 基本の表

列を `|` で区切り、ヘッダーの次の行を `---` で区切る。表の直前には空行を入れる。

**書く内容**

~~~markdown
| 操作 | 意味 |
| --- | --- |
| INSERT | データを追加する |
| UPDATE | データを更新する |
| DELETE | データを削除する |
~~~

**表示結果**

| 操作 | 意味 |
| --- | --- |
| INSERT | データを追加する |
| UPDATE | データを更新する |
| DELETE | データを削除する |

項目ごとの比較や対応関係に使う。ソース上で列幅をぴったりそろえる必要はない。

## 左寄せ・中央寄せ・右寄せ

**書く内容**

~~~markdown
| 項目 | 状態 | 件数 |
| :--- | :---: | ---: |
| テスト | 完了 | 12 |
| レビュー | 未着手 | 2 |
~~~

**表示結果**

| 項目 | 状態 | 件数 |
| :--- | :---: | ---: |
| テスト | 完了 | 12 |
| レビュー | 未着手 | 2 |

`:` を左に置けば左寄せ、両側なら中央、右なら右寄せになる。数値の列は右寄せにすると桁を見比べやすい。

## セル内で強調・リンク・改行する

**書く内容**

~~~markdown
| 項目 | 内容 |
| --- | --- |
| 優先度 | **高** |
| コマンド | `git status` |
| 対象環境 | Windows<br>VSCode |
| 参考 | [Gitの概要](GitOverview) |
~~~

**表示結果**

| 項目 | 内容 |
| --- | --- |
| 優先度 | **高** |
| コマンド | `git status` |
| 対象環境 | Windows<br>VSCode |
| 参考 | [Gitの概要](GitOverview) |

セル内で改行するときは `<br>` を使う。Markdownのソースで行を分けると、別の行として解釈されることがある。

## セルに縦棒を入れる

列の区切りと区別するため、縦棒の前にバックスラッシュを付ける。

**書く内容**

~~~markdown
| 表現 | 意味 |
| --- | --- |
| A \| B | AまたはB |
~~~

**表示結果**

| 表現 | 意味 |
| --- | --- |
| A \| B | AまたはB |

## HTMLで表を書く

単純な比較表にはMarkdownの表で十分である。HTMLの構造を明示したい場合は、次のように書ける。

**書く内容**

~~~html
<table>
  <tr><th>項目</th><th>内容</th></tr>
  <tr><td>対象</td><td>開発環境</td></tr>
</table>
~~~

**表示結果**

<table>
  <tr><th>項目</th><th>内容</th></tr>
  <tr><td>対象</td><td>開発環境</td></tr>
</table>

HTMLの表の中はHTMLで記述する。Markdownと混ぜると、太字や改行が意図どおり解釈されないことがある。GitHubでは任意のCSSやスクリプトによる装飾は使えない。

## 表にしない方が読みやすい場合

長い説明、複数段落、長いコードは、見出しと本文に分ける方が読みやすい。表には比較に必要な短い情報を置く。

参考：[GitHub公式の表の書き方](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables)。

[前：コードとエスケープ](Markdown-Code) | [次：Wikiで使う応用表現](Markdown-Advanced)
