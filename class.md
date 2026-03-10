
# Python クラス基礎教科書（.md）

> **対象**: Pythonのクラス設計を基礎から体系的に学びたい方向け。Tkinter/ttkの文脈（`class App(ttk.Frame)`）も随所で例示。
> 
> **バージョン前提**: Python 3.10+

---

## 目次

1. [クラスとインスタンス](#クラスとインスタンス)
2. [`__init__` と生成の流れ](#__init__-と生成の流れ)
3. [`self` とは何か](#self-とは何か)
4. [属性（インスタンス属性 / クラス属性）](#属性インスタンス属性--クラス属性)
5. [メソッドの種類（インスタンス / クラス / スタティック）](#メソッドの種類インスタンス--クラス--スタティック)
6. [継承（is-a）と委譲（has-a）](#継承is-aと委譲has-a)
7. [`super()` と MRO（メソッド解決順序）](#super-と-mroメソッド解決順序)
8. [抽象基底クラス(ABC)とProtocol](#抽象基底クラスabcとprotocol)
9. [プロパティ（`@property`）とカプセル化](#プロパティpropertyとカプセル化)
10. [データクラス（`@dataclass`）](#データクラスdataclass)
11. [特殊メソッド（dunder）入門](#特殊メソッドdunder入門)
12. [型ヒントと`typing`](#型ヒントとtyping)
13. [スロット（`__slots__`）でメモリ最適化](#スロット__slots__でメモリ最適化)
14. [コンテキストマネージャ（`with`）](#コンテキストマネージャwith)
15. [テストしやすいクラス設計のコツ](#テストしやすいクラス設計のコツ)
16. [Tkinter/ttk の実例で総仕上げ](#tkinterttk-の実例で総仕上げ)

---

## クラスとインスタンス

**クラス**は設計図、**インスタンス**は実体。Python では `class` で定義し、`()` で生成します。

```python
class Person:
    pass

p = Person()  # p は Person のインスタンス
```

設計図（クラス）に属性や振る舞い（メソッド）を定義し、必要な数だけインスタンス化して使います。

---

## `__init__` と生成の流れ

`__init__` は**初期化**メソッド。インスタンス生成は概ね以下の流れです。

1. `__new__` で**インスタンス用メモリの確保**（通常は意識不要）
2. `__init__` で**属性の初期化**

```python
class Person:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age
```

---

## `self` とは何か

- インスタンスメソッドの**第一引数**として慣習的に `self` を置く。
- 呼び出し側で `obj.method()` とすると、Python が自動で `self=obj` を渡します。

```python
class Counter:
    def __init__(self):
        self.value = 0
    def inc(self):
        self.value += 1

c = Counter()
c.inc()  # 実際には Counter.inc(c)
```

> **ポイント**: 「同じモジュールにあるから呼べる」のではなく、**そのメソッドがそのインスタンス（クラス）に“属している”から呼べる**（継承で得たものも含む）。

---

## 属性（インスタンス属性 / クラス属性）

- **インスタンス属性**: `self.xxx` に格納。各インスタンスごとに異なる値。
- **クラス属性**: クラス定義直下で定義。全インスタンスで共有。

```python
class AppConfig:
    VERSION = "1.0"  # クラス属性
    def __init__(self, theme: str):
        self.theme = theme  # インスタンス属性
```

---

## メソッドの種類（インスタンス / クラス / スタティック）

```python
class Math:
    def double(self, x):          # インスタンスメソッド
        return x * 2

    @classmethod
    def from_str(cls, s: str):    # クラスメソッド（cls = クラス自身）
        return cls()

    @staticmethod
    def is_even(x: int) -> bool:  # スタティックメソッド（クラスにもインスタンスにも依存しない）
        return x % 2 == 0
```

---

## 継承（is-a）と委譲（has-a）

- **継承**: 既存クラスを拡張し、「**〜は〜である（is-a）**」関係を作る。
- **委譲（合成）**: 内部に別オブジェクトを保持し、「**〜は〜を持つ（has-a）**」関係を作る。

```python
# 継承: Frame を拡張して独自ウィジェットに
class App(ttk.Frame):
    def __init__(self, master: tk.Misc):
        super().__init__(master)
        # ...

# 委譲: フレームを“持つ”管理クラス
class App2:
    def __init__(self, master: tk.Misc):
        self.frame = ttk.Frame(master)
```

> GUI では **継承**の方が自然で簡潔なことが多いが、責務分離のために**委譲**を選ぶ設計もある。

---

## `super()` と MRO（メソッド解決順序）

`super()` は **継承チェーンの“次に呼ぶべき親”** を返し、そのメソッドを呼べるようにします。多重継承でも **協調的初期化** を実現。

```python
class A:
    def __init__(self):
        print("A"); super().__init__()
class B:
    def __init__(self):
        print("B"); super().__init__()
class C(A, B):
    def __init__(self):
        print("C"); super().__init__()

C()
# 出力: C -> A -> B
```

MRO は `Class.__mro__` で確認できます。

---

## 抽象基底クラス(ABC)とProtocol

インターフェイス（仕様）をコードで表現する手段。

```python
from abc import ABC, abstractmethod

class Repository(ABC):
    @abstractmethod
    def save(self, item) -> None: ...

class MemoryRepository(Repository):
    def save(self, item) -> None:
        print("saved", item)
```

`typing.Protocol` は **構造的部分型**（ダックタイピングの型安全版）。

```python
from typing import Protocol

class SupportsRun(Protocol):
    def run(self) -> None: ...
```

---

## プロパティ（`@property`）とカプセル化

属性アクセスに**バリデーション**や**副作用**を挟みたい場合に使う。

```python
class Temperature:
    def __init__(self, celsius: float):
        self._c = celsius

    @property
    def celsius(self) -> float:
        return self._c

    @celsius.setter
    def celsius(self, value: float) -> None:
        if value < -273.15:
            raise ValueError("絶対零度未満")
        self._c = value
```

---

## データクラス（`@dataclass`）

ボイラープレート削減（`__init__`, `__repr__`, `__eq__` 等を自動生成）。

```python
from dataclasses import dataclass

@dataclass(slots=True)
class User:
    id: int
    name: str
    active: bool = True
```

---

## 特殊メソッド（dunder）入門

- `__repr__` / `__str__`: 表示文字列
- `__eq__` / `__lt__` など: 比較
- `__len__` / `__iter__`: コンテナ的ふるまい
- `__enter__` / `__exit__`: コンテキストマネージャ

```python
class Box:
    def __init__(self, items):
        self._items = list(items)
    def __len__(self):
        return len(self._items)
    def __iter__(self):
        return iter(self._items)
```

---

## 型ヒントと`typing`

- 可読性・保守性・IDE補完向上。
- ランタイム強制はしない（静的解析ツールと併用）。

```python
from typing import Iterable, Optional

def total(xs: Iterable[int], start: int = 0) -> int:
    s = start
    for x in xs:
        s += x
    return s
```

Tkinter では `master: tk.Misc` のように **広い受け口の型**にしておくと、`Tk`/`Toplevel`/`Frame` など柔軟に親を受けられます。

---

## スロット（`__slots__`）でメモリ最適化

大量インスタンスで辞書を省き、メモリ削減＆属性名ミスを検出。

```python
class Point:
    __slots__ = ("x", "y")
    def __init__(self, x: float, y: float):
        self.x = x; self.y = y
```

---

## コンテキストマネージャ（`with`）

リソースの確実な解放を保証。

```python
class Managed:
    def __enter__(self):
        print("enter"); return self
    def __exit__(self, exc_type, exc, tb):
        print("exit"); return False  # 例外は握りつぶさない

with Managed() as m:
    ...
```

---

## テストしやすいクラス設計のコツ

- **副作用を分離**（I/O とロジックを分ける）
- **インターフェイス(ABC/Protocol)** を切り出す
- **小さな純粋メソッド**を作る（引数→戻り値）
- DRY（重複排除）よりもまず **明確さ**

---

## Tkinter/ttk の実例で総仕上げ

以下は、これまで学んだ概念（継承、`master: tk.Misc`、`super()`、プロパティ、型ヒント）を織り込んだミニアプリです。

```python
import tkinter as tk
from tkinter import ttk
from typing import Optional

class App(ttk.Frame):
    """ttk.Frame を継承したメインコンテナ。"""

    def __init__(self, master: tk.Misc, *, title: str = "Demo"):
        super().__init__(master)              # ← 親=master として Tk に登録
        master.title(title)                   # ルートのタイトル設定
        self.pack(fill="both", expand=True)  # フレーム自身を配置

        self._name_var = tk.StringVar()
        self._build()

    @property
    def name(self) -> str:
        return self._name_var.get().strip()

    def _build(self) -> None:
        ttk.Label(self, text="お名前：").grid(row=0, column=0, padx=8, pady=8, sticky="w")
        entry = ttk.Entry(self, textvariable=self._name_var, width=20)
        entry.grid(row=0, column=1, padx=8, pady=8, sticky="we")
        ttk.Button(self, text="挨拶", command=self._on_greet).grid(row=1, column=1, padx=8, pady=8, sticky="e")
        self.columnconfigure(1, weight=1)

    def _on_greet(self) -> None:
        name = self.name or "World"
        ttk.Label(self, text=f"Hello, {name}!").grid(row=2, column=0, columnspan=2, padx=8, pady=4, sticky="w")

if __name__ == "__main__":
    root = tk.Tk()
    app = App(root, title="Class Basics")
    root.geometry("360x180")
    root.mainloop()
```

---

## 参考チェックリスト

- [ ] クラスとインスタンスの違いを説明できる
- [ ] `__init__` と `self` の役割を説明できる
- [ ] インスタンス/クラス属性の違いを説明できる
- [ ] 継承と委譲の違いを簡潔に言える
- [ ] `super()` が必要な理由を言語化できる
- [ ] `@property` の用途と利点を挙げられる
- [ ] `@dataclass` の利点と制約（不変/スロット等）を挙げられる
- [ ] 代表的な dunder の用途を挙げられる
- [ ] 型ヒントの利点を説明できる

---

おつかれさまでした！実務コード（特にGUIやWebアプリ）で本資料の各要素を少しずつ取り入れていくと、**読みやすく壊れにくい設計**になります。必要なら、この教科書をベースに **演習問題編** も用意できます。
