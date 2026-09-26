[Home](Home) › [Python](Python-Index)

# 「モジュールとして実行（`python -m`）」をわかりやすく理解する

このドキュメントでは、初心者がつまずきやすい  
**「`python -m` は何をしているのか？」**  
をできるだけ直感的に説明します。

---

# 🔰 結論

## `python script.py`
→ **ただのファイルを直接実行**

## `python -m package_or_module`
→ **Python がパッケージ（モジュール）として理解して実行する**

つまり：

> **-m = Python に “パッケージとして正しい実行方法” をやらせる**

という意味。

---

# 📘 1. ファイル実行とモジュール実行の違い

## ❌ `python myapp/main.py`
- 実行場所に依存して壊れやすい  
- `import utils` などの相対関係が壊れる  
- Python が「パッケージ」として扱えない

## ✔ `python -m myapp.main`
- Python が myapp を“パッケージ”として扱う  
- import が壊れない  
- どの場所から実行しても安全  

---

# 📦 2. パッケージ構造での実行例

フォルダ：

myapp/
init.py
main.py
utils.py

Copy code

実行：

python -m myapp.main

yaml
Copy code

Python は：

- myapp をパッケージと認識
- モジュールパスを自動で設定
- import を正しく処理する

---

# 🧠 3. “モジュールとして実行”の意味（本質）

Python がやっていること：

- **import 可能な単位（モジュール）として扱う**
- 正しい検索パス（PYTHONPATH）を自動設定
- パッケージ全体を 1 アプリとして起動

つまり：

> 実行に必要な「環境セットアップ」を Python が全部やってくれる。

---

# 💡 4. めっちゃ直感的な例え

`python script.py`  
→ フォルダの中で exe を直接ダブルクリックする。

`python -m package.main`  
→ OS のアプリランチャーから起動する（必要な設定込み）。

---

# 📚 5. まとめ（感覚で覚える版）

| 実行方法 | 意味 |
|---------|------|
| `python script.py` | ただのファイルとして実行 |
| `python -m package.module` | Python がパッケージ構造を理解して起動 |

---

# ✔ この理解が役立つ場面

- `python -m pip` が安全な理由  
- `python -m venv env` が動く理由  
- `python -m http.server` の仕組み  
- 自作 CLI を「`python -m mytool`」として起動できるようにする方法  
- import エラーで悩まなくなる  

---

---

[Pythonの目次](Python-Index) | [Pythonの実践](Python-Index#実践)
