[Home](Home) › [Python](Python-Index)

# 無名関数（lambda）入門

> **対象**: Python 初心者〜中級者 / Git の Wiki 用ページ
> 
> **概要**: `lambda` はその場で短い関数を定義できる **無名関数**。ソートのキー、コールバック、ワンライナー変換などに便利。ただし長い処理には不向きで、過度な使用は可読性を損なう。

---

## 1. lambda とは？
- **名前を付けずに** 1 行で定義できる **無名関数（anonymous function）**。
- **1 つの式（expression）** しか書けない（`return` や代入などの **文（statement）** は不可）。
- 関数オブジェクトなので、**変数に代入**したり **引数に渡す**用途に向く。

```python
# 構文
lambda 引数1, 引数2, ...: 返す式

# 例
square = lambda x: x * x
print(square(3))  # 9
```

> `def` との比較: 簡潔に「ちょい使い」の関数を書けるが、複雑な処理や再利用には `def` が適する。

---

## 2. def との違い・使い分け
| 観点 | `lambda` | `def` |
|---|---|---|
| 行数 | **1 行・1 式**のみ | 複数行 OK |
| 向き・用途 | ソートのキー、コールバック、ワンライナー変換 | ほとんどの通常の関数 |
| 付加情報 | docstring 不可、（本体に）型アノテ不可 | docstring・型アノテ OK |
| 可読性 | **短い時に◎**、長いと× | 長くても OK |

**原則**
- 「その場でちょっとだけ」= `lambda`
- 「後から読んで理解・再利用したい」= `def`

---

## 3. 代表的な使い方

### 3.1 ソートのキー（`sorted`, `.sort(key=...)`）
```python
pairs = [("b", 2), ("a", 3), ("c", 1)]
sorted_by_second = sorted(pairs, key=lambda t: t[1])
# => [("c", 1), ("b", 2), ("a", 3)]
```

### 3.2 `map` / `filter` のワンライナー
```python
nums = [1, 2, 3, 4, 5]
doubled = list(map(lambda x: x * 2, nums))          # [2, 4, 6, 8, 10]
evens   = list(filter(lambda x: x % 2 == 0, nums))  # [2, 4]
```
> **Python では内包表記の方が読みやすいことが多い**：
```python
doubled = [x * 2 for x in nums]
evens   = [x for x in nums if x % 2 == 0]
```

### 3.3 GUI／イベントのコールバック
```python
# 例：引数を束ねて遅延実行したいとき
handler = lambda event, id=item_id: do_something(id)
```

### 3.4 グルーピング・集計のキー
```python
from itertools import groupby
words = ["apple", "ant", "banana", "berry"]
words.sort(key=lambda s: s[0])
groups = {k: list(g) for k, g in groupby(words, key=lambda s: s[0])}
# => {'a': ['ant', 'apple'], 'b': ['banana', 'berry']}
```

### 3.5 `functools` と合わせて
```python
from functools import reduce, partial
nums = [1, 2, 3, 4]
prod = reduce(lambda a, b: a * b, nums)  # 24

times = partial(lambda a, b: a * b, 10)
times(5)  # 50
```

---

## 4. 文法メモ
- **引数は柔軟**：デフォルト値、`*args`、`**kwargs`、位置専用／キーワード専用（`/`, `*`）も利用可。
```python
f = lambda x, y=10, *args, scale=1, **kw: (x + y) * scale
f(1, 2, 3, 4, scale=0.5, debug=True)  # 1.5 * 2 = 3.0
```
- **文は不可**：代入、`return`、`if` 文、`for` 文などは書けない → **1 つの式**で値を返す。
```python
# NG（SyntaxError）
# lambda x: y = x + 1

# OK：条件は三項演算子で
f = lambda x: x if x >= 0 else -x
```
- **スコープは通常の関数と同じ**（クロージャ使用可）。

---

## 5. よくある落とし穴

### 5.1 ループ内 lambda の遅延束縛（late binding）
```python
funcs = []
for i in range(3):
    funcs.append(lambda: i)  # 実行時の i を参照

[f() for f in funcs]  # [2, 2, 2]
```
**対策**：デフォルト引数で値を束縛
```python
funcs = []
for i in range(3):
    funcs.append(lambda i=i: i)
[f() for f in funcs]  # [0, 1, 2]
```

### 5.2 乱用による可読性低下
- 複雑な式・長いロジックは `def` に逃がす。
- **1 行で自然に読める範囲**に留める。

---

## 6. 型ヒントと lambda
`lambda` 自体には docstring や関数本体への型アノテーションを直接付けられません。必要なら **受け側**に型を付けます。

```python
from typing import Callable

def apply_twice(f: Callable[[int], int], x: int) -> int:
    return f(f(x))

apply_twice(lambda x: x + 1, 3)  # 5
```

---

## 7. 実務での指針（いつ使う？）
- **ソートのキー・グルーピングのキー**：価値大。
- **コールバック（GUI/イベント/非同期ハンドラ）**：1 行なら○。
- **内包表記で十分読めるとき**：`lambda + map/filter` より内包表記が◎。
- **2 行以上になりそう**：素直に `def`。

---

## 8. ミニ演習
1. 文字列リストを**長さ**でソート（同長なら辞書順）。
2. 数値リストから **3 の倍数だけ** 抜き出す（`filter` と内包表記の両方で）。
3. `(名前, 年齢)` のタプルリストを **年齢降順・同率なら名前昇順** でソート。

**例（1 の答え）**
```python
words = ["python", "is", "great", "and", "fast"]
sorted(words, key=lambda s: (len(s), s))
```

---

## 9. 関連リンク（公式ドキュメント）
- *Lambda expressions*（Python Language Reference）: https://docs.python.org/3/reference/expressions.html#lambda
- *Functional Programming HOWTO*（`map`/`filter`/`reduce`）: https://docs.python.org/3/howto/functional.html

> Wiki のメニュー提案：**言語仕様 > 関数 > 無名関数（lambda）** にこのページを配置すると見通しが良いです。


---

[Pythonの目次](Python-Index) | [Pythonの実践](Python-Index#実践)
