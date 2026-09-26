[Home](Home) › [Markdown](Markdown-Index) › [Markdownの基礎](MarkdownBasics)

# Markdown：Wikiで使う応用表現

基本の記法に加え、GitHub Wikiで使うチェックリスト・折りたたみ・図をまとめる。

## チェックリスト

**書く内容**

~~~markdown
- [x] 目的を記載する
- [x] 手順を記載する
- [ ] 表示を確認する
~~~

**表示結果**

- [x] 目的を記載する
- [x] 手順を記載する
- [ ] 表示を確認する

未完了は `[ ]`、完了は `[x]` で表す。Wiki本文では、編集画面で記号を書き換えて保存する方法で状態を管理できる。

## 長い補足を折りたたむ

`summary` に常時表示する見出しを書き、`details` の内側に補足を置く。

**書く内容**

~~~html
<details>
<summary>設定例を開く</summary>

**対象環境**

- Windows
- VSCode

</details>
~~~

**表示結果**

<details>
<summary>設定例を開く</summary>

**対象環境**

- Windows
- VSCode

</details>

「設定例を開く」を押すと本文が表示される。Markdown部分の前後の空行もコピーする。必ず読んでほしい手順は折りたたまず、長いログや補足に使うとよい。

参考：[GitHub公式の折りたたみ](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections)。

## Mermaidで流れを図にする

**書く内容**

~~~~markdown
```mermaid
flowchart LR
    A[編集] --> B[表示確認]
    B --> C[保存]
```
~~~~

**表示結果**

```mermaid
flowchart LR
    A[編集] --> B[表示確認]
    B --> C[保存]
```

`LR` は左から右への配置、`-->` は矢印、角括弧内は表示する文字である。`LR` を `TD` に変えると、上から下への図になる。通常のMarkdownエディターでは、Mermaidの表示に追加機能が必要な場合がある。

参考：[GitHub公式の図の作成](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)。

## 注記を付ける

このWikiでは、引用に「補足」「注意」などを添えると分かりやすい。

**書く内容**

~~~markdown
> **補足**：この例はWindows向けである。
~~~

**表示結果**

> **補足**：この例はWindows向けである。

### 脚注はWikiでは非対応

次の脚注記法はGitHubのMarkdown文書で使えるが、GitHub Wikiでは脚注として表示されない。

~~~markdown
環境により手順が異なる[^1]。

[^1]: OSやバージョンを確認する。
~~~

Wikiで同じ内容を伝えるなら、次のように記載する。

**書く内容**

~~~markdown
環境により手順が異なる。

> 補足：OSやバージョンを確認する。
~~~

**表示結果**

環境により手順が異なる。

> 補足：OSやバージョンを確認する。

参考：[GitHub公式の脚注の対応範囲](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#footnotes)。

## 編集者向けのコメントを残す

**書く内容**

~~~markdown
公開される説明文。
<!-- 次回更新時に例を追加する -->
~~~

**表示結果**

公開される説明文。
<!-- 次回更新時に例を追加する -->

コメントは表示画面では見えないが、ソースや編集履歴には残る。公開したくない情報を隠す仕組みではない。

[前：表の書き方](Markdown-Tables) | [次：コピー用テンプレート](Markdown)
