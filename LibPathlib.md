[Home](Home) › [Python](Python-Index)


# 📁 Python `pathlib` チートシート
Python でファイルパスを扱う際には、従来の `os.path` よりも **直感的・安全・クロスプラットフォーム** な `pathlib` が推奨されています。  
ここでは実務でよく使う操作を中心にまとめます。

---

## 1. Path オブジェクトの作成
```python
from pathlib import Path

p = Path("data/file.txt")
```

---

## 2. 現在のディレクトリ / ホームディレクトリ
```python
Path.cwd()   # カレントディレクトリ
Path.home()  # ホームディレクトリ(C:\Users\kawano\)
```

---

## 3. パスの結合（最重要）
```python
ROOT = Path("project")
file_path = ROOT / "data" / "lifelog.db"
```

内部的にはこれと同じ：
```python
ROOT.joinpath("data", "lifelog.db")
```

---

## 4. 絶対パス取得
```python
Path("file.txt").resolve()
```

---

## 5. 親ディレクトリの取得
```python
p = Path("/a/b/c/file.txt")

p.parent        # /a/b/c
p.parents[0]    # /a/b/c
p.parents[1]    # /a/b
p.parents[2]    # /a
```

---

## 6. ファイルの存在確認
```python
p.exists()
p.is_file()
p.is_dir()
```

---

## 7. ファイル作成
```python
Path("test.txt").touch()
```

---

## 8. ディレクトリ作成
```python
Path("data").mkdir()
```

親フォルダごと作る：
```python
Path("data/logs").mkdir(parents=True, exist_ok=True)
```

---

## 9. ファイルの読み書き（便利）

### 書き込み
```python
Path("note.txt").write_text("hello")
```

### 読み込み
```python
text = Path("note.txt").read_text()
```

### バイナリ
```python
Path("image.png").read_bytes()
```

---

## 10. ファイル一覧取得
```python
for p in Path("data").iterdir():
    print(p)
```

---

## 11. 再帰探索（サブディレクトリ含む）
```python
Path("data").rglob("*.txt")
```

---

## 12. ファイル名・拡張子の取得
```python
p = Path("data/file.txt")

p.name      # file.txt
p.stem      # file
p.suffix    # .txt
```

---

## 13. パスの変更

### 拡張子変更
```python
p.with_suffix(".json")
```

### ファイル名変更
```python
p.with_name("new_file.txt")
```

---

## 14. 削除

### ファイル削除
```python
Path("file.txt").unlink()
```

### フォルダ削除
```python
import shutil
shutil.rmtree("folder")
```

---

## 15. glob 検索
```python
Path("logs").glob("*.log")
```

再帰：  
```python
Path("logs").rglob("*.log")
```

---

## 16. パスを文字列に変換
```python
str(Path("data/file.txt"))
```

---

## 17. 実務で役立つプロジェクトルートの取得
```python
from pathlib import Path

ROOT = Path(__file__).resolve()

while not (ROOT / "pyproject.toml").exists():
    ROOT = ROOT.parent

DB_PATH = ROOT / "data" / "lifelog.db"
```


---

[Pythonの目次](Python-Index) | [Pythonの実践](Python-Index#実践)
