[Home](Home) › [Python](Python-Index)

# Python 実行とパッケージ管理の基本まとめ

このドキュメントでは、Python を使う上で重要な  
**`python -m` の意味** と  
**pip の正しい使い方（特に venv と合わせた運用）**  
について簡潔にまとめます。

---

## `python -m` とは？

`-m` は **モジュールとして実行する** という意味です。

python -m モジュール名

markdown
Copy code

Python はファイルではなく、**モジュール検索パス（PYTHONPATH）** の中から指定されたモジュールを探して実行します。

### メリット

- パッケージ全体をアプリとして実行できる  
- import パスの問題が起きにくい  
- CLI（コマンドラインツール）を作りやすい  

### 例

python -m pkg_name
python -m http.server
python -m venv env

yaml
Copy code

---

## pip を使うなら `python -m pip` が安全

### `pip install` だと危険な理由

- OS が見つけた「どれかの pip」を使う  
- 複数 Python がある環境だと、**意図しない場所にパッケージが入る事故が起きる**

### 推奨：`python -m pip install`

python -m pip install requests
python -m pip install -U pip

yaml
Copy code

これなら **実行している Python の pip を確実に使う** ことができます。

---

## venv でも（むしろ venv だからこそ）同じ

venv（仮想環境）はプロジェクト専用の Python を作る仕組みです。

そのため、pip も Python 本体も複数存在することになり、  
`pip install` では **間違った Python にインストールする可能性がさらに高くなります**。

### venv では必ず：

(venv) > python -m pip install パッケージ名

yaml
Copy code

---

## まとめ

- `python -m` は **モジュールとして実行**するオプション  
- pip は **常に `python -m pip install` が安全**  
- venv ではとくに `python -m pip` を使う  
- `pip install` は意図しない Python に入りがちなので非推奨

---

---

[Pythonの目次](Python-Index) | [Pythonの実践](Python-Index#実践)
