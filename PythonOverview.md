[Home](Home) › [Python](Python-Index)


# Python 概要

Pythonは「読みやすさ・書きやすさ・適度な表現力」を軸に設計された汎用プログラミング言語。学習コストが低いわりに、Web開発、データ分析、機械学習、スクリプト自動化、インフラ運用など守備範囲が広い。

---

## 1. 言語の哲学と設計の流儀
- **読みやすさ最優先**: インデントでブロックを表現。波括弧やセミコロンに頼らない。
- **一つの方法がベター**: 同じことをやるにも“明確で1つのやり方”を好む（The Zen of Python）。
- **バッテリー同梱**: 豊富な標準ライブラリで日常の処理はだいたいこなせる。

```python
import this  # The Zen of Python が表示される
```

---

## 2. 基本構文とデータ型
- **スカラー**: `int`, `float`, `bool`, `None`
- **コレクション**: `list`（可変配列）, `tuple`（イミュータブル）, `dict`（連想配列）, `set`（集合）
- **文字列**: `str` はUnicode。f-stringで埋め込みが快適。

```python
name = "Kota"
age = 32
print(f"{name} is {age} years old")  # f-string

nums = [1, 2, 3]
squared = [n*n for n in nums]       # リスト内包表記
uniq = {1, 1, 2}
user = {"name": name, "age": age}
```

---

## 3. 制御構文と関数
- **条件分岐**: `if/elif/else`
- **ループ**: `for` はイテレータ志向、`while` もあり
- **関数**: `def` で定義。デフォルト引数、可変長引数、キーワード専用引数に対応。

```python
def greet(name: str, /, *, loud: bool = False) -> str:  # 位置専用とキーワード専用の混在
    msg = f"hello {name}"
    return msg.upper() if loud else msg

for i in range(3):
    print(greet("world", loud=(i % 2 == 0)))
```

---

## 4. 例外とコンテキストマネージャ
```python
try:
    x = 1 / 0
except ZeroDivisionError as e:
    print("zero div:", e)
finally:
    print("always here")

# with 構文でリソースを自動解放
with open("example.txt", "w", encoding="utf-8") as f:
    f.write("hello")
```

---

## 5. オブジェクト指向の基本
- クラス、継承、特殊メソッド（`__str__`, `__repr__`, `__len__` など）
- データクラスでボイラープレートを削減

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

p = Point(1.0, 2.5)
print(p)
```

---

## 6. モジュール・パッケージ・仮想環境
- **モジュール**: `.py` ファイル1つがモジュール。
- **パッケージ**: ディレクトリ単位。`__init__.py` があればパッケージ扱い。
- **仮想環境**: プロジェクトごとに依存関係を分離。

```bash
python -m venv .venv
source .venv/bin/activate   # Windowsは .venv\Scripts\activate
pip install requests
pip freeze > requirements.txt
```

---

## 7. 型ヒントと静的解析
- ランタイムは動的型付け、だけど**型ヒント**で可読性と保守性を向上。
- `mypy`, `pyright` などのツールで静的チェック。

```python
from typing import Iterable

def total(xs: Iterable[int]) -> int:
    return sum(xs)
```

---

## 8. 非同期（asyncio）
- 協調的マルチタスクでI/O待ちを効率化。

```python
import asyncio

async def fetch(n):
    await asyncio.sleep(0.1)
    return n

async def main():
    res = await asyncio.gather(*(fetch(i) for i in range(5)))
    print(res)

asyncio.run(main())
```

---

## 9. 標準ライブラリのいいところ
- `pathlib`… パス操作をオブジェクト指向で
- `datetime`, `zoneinfo`… 時間/タイムゾーン
- `subprocess`… 外部プロセス実行
- `json`, `csv`, `sqlite3`… データ入出力
- `logging`… ログ一元化
- `functools`, `itertools`… イテレータ操作や高階関数

---

## 10. ツールチェーンと品質向上
- **フォーマッタ**: `black`, `ruff`（linterも高速）
- **テスト**: `pytest` が事実上の標準。`unittest` も標準ライブラリにあり。
- **型チェック**: `mypy` / `pyright`
- **CI**: GitHub Actions などで自動実行。

```bash
pip install pytest
pytest -q
```

---

## 11. パフォーマンスの勘所
- ホットスポットを `cProfile` で特定 → アルゴリズム改善 or `numpy` に寄せる
- 並列実行はGILの影響あり。CPUバウンドは`multiprocessing`、I/Oバウンドは`asyncio`や`threading`
- 必要ならC拡張、`numba`、`cython`、`pydantic-core`系の最適化も視野

---

## 12. よく使うエコシステム
- **データ分析/可視化**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `polars`
- **機械学習**: `scikit-learn`, `tensorflow`, `pytorch`
- **Web**: `FastAPI`, `Django`, `Flask`
- **APIクライアント/HTTP**: `requests`, `httpx`
- **CLI**: `typer`, `click`

---

## 13. 実行方法いろいろ
```bash
# スクリプト実行
python script.py

# モジュールとして実行（パッケージのエントリポイント）
python -m package_name

# 対話モード
python
```

---

## 14. スタイルとベストプラクティス（要点）
- PEP 8（コーディング規約）を尊重
- 早めに仮想環境、`requirements.txt` または `pyproject.toml` を整備
- テスト自動化と型チェックをCIに組み込む
- ログと例外で失敗の理由を可視化

---

## 15. まとめ
読みやすくて、標準ライブラリが強力、エコシステムも厚い。原則を押さえたうえで、`venv` と `pytest`、`black` あたりから整えていくと、保守性の高いプロジェクトが作りやすい。


---

[Pythonの目次](Python-Index) | [Pythonの実践](Python-Index#実践)
