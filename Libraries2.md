pathlib チートシート

Pythonでファイルパスを扱うときは os.path より pathlib が推奨されています。
直感的で読みやすく、クロスプラットフォーム対応です。

1. Pathオブジェクト作成
from pathlib import Path

p = Path("data/file.txt")

現在のディレクトリ

Path.cwd()

ホームディレクトリ

Path.home()
2. パス結合（最重要）
ROOT = Path("project")
file_path = ROOT / "data" / "lifelog.db"

これは内部的に

ROOT.joinpath("data", "lifelog.db")

と同じ。

3. 絶対パス取得
Path("file.txt").resolve()
4. 親ディレクトリ
p = Path("/a/b/c/file.txt")

p.parent
p.parents[0]
p.parents[1]
p.parents[2]

例

/a/b/c/file.txt
        ↑ parent
/a/b/c
/a/b
/a
5. ファイル存在確認
p.exists()
p.is_file()
p.is_dir()
6. ファイル作成
Path("test.txt").touch()
7. ディレクトリ作成
Path("data").mkdir()

親フォルダもまとめて作る

Path("data/logs").mkdir(parents=True, exist_ok=True)
8. ファイル読み書き（かなり便利）

書き込み

Path("note.txt").write_text("hello")

読み込み

text = Path("note.txt").read_text()

バイナリ

Path("image.png").read_bytes()
9. ファイル一覧取得
for p in Path("data").iterdir():
    print(p)
10. 再帰探索
Path("data").rglob("*.txt")
11. ファイル名・拡張子
p = Path("data/file.txt")

p.name
p.stem
p.suffix

結果

file.txt
file
.txt
12. パス変更

拡張子変更

p.with_suffix(".json")

ファイル名変更

p.with_name("new_file.txt")
13. 削除

ファイル削除

Path("file.txt").unlink()

フォルダ削除

import shutil
shutil.rmtree("folder")
14. glob検索
Path("logs").glob("*.log")

再帰

Path("logs").rglob("*.log")
15. パスを文字列に変換
str(Path("data/file.txt"))
16. 実務でよく使うプロジェクトルート取得
from pathlib import Path

ROOT = Path(__file__).resolve()

while not (ROOT / "pyproject.toml").exists():
    ROOT = ROOT.parent

DBパス

DB_PATH = ROOT / "data" / "lifelog.db"