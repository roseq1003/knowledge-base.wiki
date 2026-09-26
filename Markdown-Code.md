[Home](Home) › [Markdown](Markdown-Index) › [Markdownの基礎](MarkdownBasics)

# Markdown：コードとエスケープ

## 文中のコマンドを囲む

バッククォート1個で囲む。シングルクォートとは別の記号である。

**書く内容**

~~~markdown
変更の確認には `git status` を使う。
~~~

**表示結果**

変更の確認には `git status` を使う。

コマンド名、ファイル名、変数名などを本文と区別できる。

## 複数行のコードを載せる

開始と終了の行にバッククォート3個を書く。開始側の後ろには言語名を指定できる。

**書く内容**

~~~~markdown
```python
name = "Wiki"
print(f"Hello, {name}")
```
~~~~

**表示結果**

```python
name = "Wiki"
print(f"Hello, {name}")
```

言語名は色分けのための指定であり、コードが実行されるわけではない。

| 載せる内容 | 言語名の例 |
| --- | --- |
| Python | `python` |
| SQL | `sql` |
| PowerShell | `powershell` |
| Bash・Gitコマンド | `bash` |
| JSON / YAML | `json` / `yaml` |
| 装飾不要のログ・フォルダー構成 | `text` |
| Markdownの書き方そのもの | `markdown` |

## フォルダー構成を載せる

**書く内容**

~~~~markdown
```text
project/
├─ src/
├─ tests/
└─ README.md
```
~~~~

**表示結果**

```text
project/
├─ src/
├─ tests/
└─ README.md
```

空白と改行が保持されるため、構成図やログにも向いている。

## 手順の中にコードを入れる

手順に属する行は、項目本文の開始位置に合わせて字下げする。次の `1. ` に続く本文は4文字目から始まるため、コードの行頭には半角スペース3個を入れる。

**書く内容**

~~~~markdown
1. 現在の状態を確認する。

   ```bash
   git status
   ```

2. 差分を確認する。
~~~~

**表示結果**

1. 現在の状態を確認する。

   ```bash
   git status
   ```

2. 差分を確認する。

## バッククォート3個そのものを見せる

Markdownの解説を書く場合は、外側を4個、内側を3個にする。外側の終了行も4個で閉じる。

**書く内容**

~~~~~text
````markdown
```sql
SELECT * FROM users;
```
````
~~~~~

**表示結果**

````markdown
```sql
SELECT * FROM users;
```
````

表示結果をコピーすると、SQLのコードブロックを作るMarkdownが得られる。

## 記号を装飾にせず表示する

### バックスラッシュで打ち消す

**書く内容**

~~~markdown
\# これは見出しではない
\*これは斜体ではない\*
~~~

**表示結果**

\# これは見出しではない
\*これは斜体ではない\*

### 記法そのものを文中に置く

**書く内容**

~~~markdown
太字は `**文字**` と書く。
~~~

**表示結果**

太字は `**文字**` と書く。

参考：[GitHub公式のコードブロック](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks)。

[前：リンクと画像](Markdown-Links) | [次：表の書き方](Markdown-Tables)
