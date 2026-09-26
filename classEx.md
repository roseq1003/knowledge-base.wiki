[Home](Home) › [Python](Python-Index)


# プロパティ・メソッド・インスタンス属性の違い（実務向け完全版）

> Python クラス設計で頻出の3要素 **インスタンス属性 / メソッド / プロパティ** を、違い・使い分け・実務Tips・アンチパターンまで網羅。

---

## 目次
1. [用語の定義と要点早見表](#用語の定義と要点早見表)
2. [インスタンス属性](#インスタンス属性)
3. [メソッド](#メソッド)
4. [プロパティ（@property）](#プロパティproperty)
5. [クラス属性との位置づけ](#クラス属性との位置づけ)
6. [使い分けの指針（実務判断フロー）](#使い分けの指針実務判断フロー)
7. [アンチパターンと注意点](#アンチパターンと注意点)
8. [実務Tips（テスト・パフォーマンス・設計）](#実務tipsテストパフォーマンス設計)
9. [発展：関連するPython機能](#発展関連するpython機能)
10. [GUI/Tkinterでの応用例](#guitkinterでの応用例)
11. [チェックリスト（レビュー時）](#チェックリストレビュー時)

---

## 用語の定義と要点早見表

| 種類 | 役割 | 呼び方 | 実体 | 主な用途 |
|---|---|---|---|---|
| **インスタンス属性** | データそのもの | `obj.x` | 変数（各インスタンスが固有に保持） | 状態・設定・入力値 |
| **メソッド** | 動作・処理 | `obj.f()` | 関数 | 保存/計算/通信などのアクション |
| **プロパティ** | 値に見える計算/検証付きアクセス | `obj.x` | 関数（属性風に見せる） | 計算値、読み取り専用、検証付き更新 |

**キモ**：
- 「ただの値」→ **インスタンス属性**
- 「明確な処理」→ **メソッド**
- 「値“に見える”が裏で処理したい」→ **プロパティ**

---

## インスタンス属性

### 概要
- `self.xxx = 値` で定義する **各インスタンス固有**のデータ。
- ゲッター/セッターは不要。素直さ・可読性に優れる。

### 例
```python
class User:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age
```

### 使いどころ
- 入力値・状態（UIの選択、フラグ、キャッシュ）
- 設定（タイムアウト、パス、スイッチ）

### 注意
- 直接上書きされることを前提にするなら公開（`name`）でOK。
- 隠蔽したい/検証したいなら `_name` + プロパティへ（後述）。

---

## メソッド

### 概要
- 明確な **アクション** を表す（副作用や外部I/Oを含むことも多い）。
- `()` が必要。引数で振る舞いを変えられる。

### 例
```python
class Report:
    def save(self, path: str) -> None:
        with open(path, 'w', encoding='utf-8') as f:
            f.write('data')
```

### 使いどころ
- 保存/読込、計算のトリガー、状態遷移、API呼び出し、UIイベントハンドラ。

### 命名指針
- 動詞で始める：`save()`, `load()`, `recalculate()`, `refresh()`。

---

## プロパティ（`@property`）

### 概要
- **属性アクセスの文法で** ゲッター/セッター/デリーターを提供する構文糖。
- 値っぽさを保ちながら、裏で検証・加工・キャッシュができる。

### 読み取り専用
```python
class App:
    def __init__(self, version: str):
        self._version = version

    @property
    def version(self) -> str:
        return self._version  # 書き換え不可にしたい
```

### 検証付きセッター
```python
class User:
    def __init__(self):
        self._age = 0

    @property
    def age(self) -> int:
        return self._age

    @age.setter
    def age(self, value: int) -> None:
        if value < 0:
            raise ValueError('age must be >= 0')
        self._age = value
```

### 計算値を“値らしく”
```python
class Rect:
    def __init__(self, w: float, h: float):
        self.w, self.h = w, h

    @property
    def area(self) -> float:
        return self.w * self.h
```

### 使いどころ
- 読み取り専用、入力検証、キャッシュ/遅延評価（`functools.cached_property` も参照）。

### 命名指針
- **名詞**で、値らしい名前：`area`, `full_name`, `price_with_tax`。
- 動作は感じさせない（`run`, `save` はNG）。

---

## クラス属性との位置づけ

### 概要
- **クラス定義直下**で定義し、**全インスタンスで共有**される値。
```python
class Config:
    VERSION = '1.0'  # クラス属性（共有）
    def __init__(self, theme: str):
        self.theme = theme  # インスタンス属性（個別）
```

### 使いどころ
- 定数、既定値、共通設定、統計カウンタ、共有キャッシュ。

### 注意
- `obj.VERSION = '2.0'` と **インスタンスに代入すると“シャドウ”** され、クラス属性とは別物になる。共有を書き換えるときは **`Config.VERSION = '2.0'`** のようにクラスから操作。

---

## 使い分けの指針（実務判断フロー）

1) それは **値** か **動作** か？
   - 動作 → **メソッド**。
   - 値 → 2) へ。
2) 値アクセス時に **検証/加工/キャッシュ** が必要？
   - はい → **プロパティ**。
   - いいえ → **インスタンス属性**。
3) 値を **共有** したい？
   - はい → **クラス属性**。

---

## アンチパターンと注意点

### 1. プロパティで重い処理や副作用
```python
@property
def data(self):
    return requests.get(self.url).json()  # 読むたび通信 → 地雷
```
- **属性アクセスに見える**のに重い/失敗する可能性は驚きの元。
- 対策：明示メソッド `fetch_data()`、または `cached_property` + 失敗時の戦略。

### 2. 名前衝突・無限再帰
```python
class Bad:
    @property
    def name(self):
        return self.name  # 自分を呼んで再帰 → RecursionError
```
- 実体は別名（`_name`）にして、プロパティは公開名（`name`）。

### 3. セッターの検証漏れ
- 範囲チェック・型チェックなしで代入できると後続で破綻。

### 4. クラス属性の意図しないシャドウ
```python
cfg1 = Config('dark')
cfg1.VERSION = '2.0'  # インスタンスに属性が生まれ、共有を更新できていない
```
- 共有を書き換えたいときは **クラスから**。

### 5. 過度なプロパティ化
- 何でもプロパティにすると可読性が落ちる。**シンプル最優先**。

---

## 実務Tips（テスト・パフォーマンス・設計）

### テスト容易性
- プロパティの検証ロジックは **単体テスト**を書いて守る。
- 重い計算はメソッドに出して **モック/スタブ** しやすくする。

### パフォーマンス
- 頻繁に読む計算値は `functools.cached_property` で **一度だけ計算** し、以降はキャッシュ。
```python
from functools import cached_property

class Dataset:
    def __init__(self, rows):
        self.rows = rows

    @cached_property
    def summary(self):
        # 高コスト集計
        return compute_summary(self.rows)
```
- ただし **可変状態に依存** するならキャッシュ破棄の戦略が必要（再生成メソッドを用意）。

### 設計（命名/責務）
- メソッドは **動詞句**、プロパティは **名詞句**。
- データの実体は `_xxx` に持たせ、公開は `xxx`（プロパティ）で提供。
- “値に見える”ものに副作用を混ぜない。

### データクラスとの相性
- `@dataclass` は **データ保持**に最適：フィールド＝インスタンス属性。
- 追加の計算は **プロパティ**、I/Oは **メソッド** に分離。

---

## 発展：関連するPython機能

- **デスクリプタ（descriptor）**：`@property` の土台。`__get__`, `__set__`, `__delete__` を実装したオブジェクトで、高度な属性制御が可能。
- **`__getattr__` / `__getattribute__`**：属性アクセスのフック。動的委譲や遅延ロードで使えるが慎重に。
- **`__slots__`**：大量インスタンスでのメモリ削減。動的属性追加を制限。
- **`typing`**：型ヒントでプロパティやメソッドの意図を明確化し、IDE 補完を強化。

---

## GUI/Tkinterでの応用例

### StringVar を“値らしく”見せるプロパティ
```python
import tkinter as tk
from tkinter import ttk

class App(ttk.Frame):
    def __init__(self, master: tk.Misc):
        super().__init__(master)
        self._path_var = tk.StringVar()

    @property
    def path(self) -> str:
        return self._path_var.get()

    @path.setter
    def path(self, value: str) -> None:
        # ここでパス検証などを挟める
        self._path_var.set(value)
```
- UI からは `self._path_var` をバインド、ロジック層からは `self.path` を値として扱える。**UI とロジックの境界が綺麗**になる。

### ボタン活性/非活性をプロパティで表現
```python
class Form:
    def __init__(self):
        self._ready = False

    @property
    def ready(self) -> bool:
        return self._ready

    @ready.setter
    def ready(self, v: bool) -> None:
        self._ready = bool(v)
        # ここでボタン state 切替などの副作用は避け、
        # 明示メソッド self.update_ui() に委ねる方が保守的
```

---

## チェックリスト（レビュー時）
- [ ] これは **値** か **動作** か？（値→属性/プロパティ、動作→メソッド）
- [ ] 値アクセスで **検証/加工/キャッシュ** が必要？（必要ならプロパティ）
- [ ] プロパティに **重い処理/副作用** はないか？
- [ ] **命名規約**：メソッド=動詞、プロパティ=名詞。
- [ ] **クラス属性のシャドウ** を起こしていないか？
- [ ] `@dataclass` でシンプル化できないか？
- [ ] テスト容易性は確保されているか？（検証ロジックの単体テスト）

---

## まとめ
- **インスタンス属性**＝データ、**メソッド**＝動作、**プロパティ**＝値に見える処理。
- 「値に見えるものに副作用を混ぜない」を合言葉に、**シンプルで意図が伝わる API** を設計しよう。



---

[Pythonの目次](Python-Index) | [Pythonの実践](Python-Index#実践)
