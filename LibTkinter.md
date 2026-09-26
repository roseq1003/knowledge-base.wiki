[Home](Home) › [知識・基礎](Knowledge)


# Tkinter 基礎まとめ

## 1. Tkinter とは
Python 標準ライブラリの GUI ライブラリ。追加インストール不要。

特徴:
- 軽量
- どの OS でも動く
- シンプルな UI のデスクトップツールを作るのに向く

---

## 2. 最小構成
```python
import tkinter as tk

root = tk.Tk()
root.mainloop()
```

`Tk()` がウィンドウ生成、`mainloop()` がイベントループ開始。

---

## 3. ウィジェットの基本
主要ウィジェット一覧:
- `Label` : テキスト表示
- `Entry` : 1行入力
- `Text` : 複数行入力
- `Button` : ボタン
- `Frame` : コンテナ
- `LabelFrame` : 罫線つきコンテナ
- `Checkbutton` / `Radiobutton`
- `Listbox`
- `Canvas`
- `ttk` 系（テーマ付きの高品質ウィジェット）

---

## 4. 画面配置（geometry manager）
Tkinter には3種類ある。

### pack
ざっくり配置。
```python
widget.pack(side="left", fill="x", expand=True)
```

### grid
表のように配置。
```python
widget.grid(row=0, column=1, padx=8, pady=4)
```

### place
絶対座標。特殊なときだけ使う。

---

## 5. StringVar / IntVar / BooleanVar
ウィジェットと値を同期するコントロール変数。

```python
var = tk.StringVar()
entry = tk.Entry(root, textvariable=var)
var.set("hello")  # Entry 表示が変わる
print(var.get())  # Entry の内容が取れる
```

変更検知:
```python
def on_change(*_):
    print(var.get())
var.trace_add("write", on_change)
```

---

## 6. ファイルダイアログ
```python
from tkinter import filedialog

path = filedialog.askopenfilename()
```

複数:
```python
paths = filedialog.askopenfilenames()
```

フォルダ選択:
```python
dirpath = filedialog.askdirectory()
```

---

## 7. コールバック（イベント処理）
Button など、`command=` で関数を登録。

```python
def run():
    print("clicked")

btn = tk.Button(root, text="実行", command=run)
```

より細かいイベント（キー入力など）:
```python
root.bind("<KeyPress>", lambda e: print(e.keysym))
```

---

## 8. after（タイマー処理）
一定時間後に処理する。
```python
def loop():
    print("tick")
    root.after(1000, loop)

root.after(1000, loop)
```

---

## 9. スレッドとの併用
Tkinter は UI 操作がメインスレッド限定。
バックグラウンド処理に thread を使う場合は、UI 更新を after で戻す。

```python
import threading

def task():
    result = heavy()
    root.after(0, lambda: var.set(result))

threading.Thread(target=task).start()
```

---

## 10. ttk（モダン UI ウィジェット）
標準の tk より見た目が良い。

```python
from tkinter import ttk
btn = ttk.Button(root, text="OK")
```

テーマ変更:
```python
style = ttk.Style()
style.theme_use("clam")
```

---

## 11. よくあるミス
- `Tk()` を複数作る → ダメ（トップレベルは１つ）
- `StringVar()` を Tk より前に作る → ダメ
- `grid` と `pack` を同じコンテナで混ぜる → ダメ
- 無限ループを GUI に書く → `after()` を使う

---

## 12. 最低限の実用テンプレ
```python
import tkinter as tk
from tkinter import ttk, filedialog

root = tk.Tk()
root.title("Sample App")

path_var = tk.StringVar()

def select_file():
    p = filedialog.askopenfilename()
    if p:
        path_var.set(p)

frame = ttk.Frame(root, padding=12)
frame.pack(fill="x")

entry = ttk.Entry(frame, textvariable=path_var, width=40)
entry.pack(side="left", fill="x", expand=True)

btn = ttk.Button(frame, text="参照", command=select_file)
btn.pack(side="left", padx=8)

root.mainloop()
```

---

## 実装解説

# Tkinter スニペット徹底解説（StringVar + ファイルダイアログ）

このドキュメントは、次のコードを土台に**動作の流れ**と**各APIの要点**を噛み砕いて解説する。

```python
import tkinter as tk
from tkinter import filedialog, ttk

root = tk.Tk()
path_var = tk.StringVar(value="")  # 初期値

def select_file():
    path = filedialog.askopenfilename(title="ファイルを選択",
                                      filetypes=(("CSV", "*.csv"), ("すべてのファイル", "*.*")))
    if path:
        path_var.set(path)  # ← ここが “値のバインド（束縛）”
        # Entry の表示も自動で変わる

def on_var_changed(*_):
    print("選択されたパス:", path_var.get())

# 変化をフック（write: 書き込み時, read: 読み取り時, unset: 破棄時）
path_var.trace_add("write", on_var_changed)

frame = ttk.Frame(root, padding=12)
frame.pack(fill="x")

entry = ttk.Entry(frame, textvariable=path_var, width=40)
entry.pack(side="left", fill="x", expand=True)
ttk.Button(frame, text="参照…", command=select_file).pack(side="left", padx=6)

root.mainloop()
```

---

## 全体像（何をしているか）
- Tk のルートウィンドウを作る
- `StringVar` を用意して `Entry` にバインド（双方向同期）
- 「参照…」ボタンでファイルダイアログを開く
- 選ばれたパスを `StringVar` に `set` → Entry 表示が自動更新
- `StringVar` の変化を `trace_add("write", ...)` でフックし、変更のたびにログ出力
- `mainloop()` でイベントループを回して GUI を動かす

---

## 実行時の処理フロー（イベント駆動の流れ）
1. **起動**: `root = tk.Tk()` でトップレベル生成。各ウィジェットを配置。
2. **待機**: `root.mainloop()` がイベントループ開始。操作を待つ。
3. **ボタン押下**: `command=select_file` が呼ばれてファイルダイアログを表示。
4. **ファイル選択**: `path` にフルパス（キャンセルなら空文字）。
5. **値のセット**: `path_var.set(path)` → Entry が自動更新、`trace` も発火。
6. **ログ**: `on_var_changed` が呼ばれ、選択パスを `print`。

---

## パーツごとの解説

### 1) ルートウィンドウ
```python
root = tk.Tk()
```
アプリ本体。**1回だけ**作る。複数作ると挙動が壊れがち。別ウィンドウが欲しいなら `tk.Toplevel`。

### 2) コントロール変数（StringVar）
```python
path_var = tk.StringVar(value="")
```
ウィジェットと値を**双方向同期**するための変数。`Entry(textvariable=path_var)` に渡すと、
- `set()` で Entry 表示が変わる
- 手入力した値は `get()` で取れる

### 3) ファイルダイアログ
```python
path = filedialog.askopenfilename(title="ファイルを選択",
                                  filetypes=(("CSV", "*.csv"), ("すべてのファイル", "*.*")))
```
モーダルダイアログでパスを返す。キャンセル時は空（falsy）。`filetypes` は `(表示名, パターン)` の並び。

### 4) 値をセット（＝バインド）
```python
if path:
    path_var.set(path)
```
`set()` した瞬間に Entry 表示が更新され、さらに `trace_add` のコールバックが起動する。

### 5) 変更監視（trace_add）
```python
path_var.trace_add("write", on_var_changed)
```
`"write" | "read" | "unset"` のうち、実用上は `"write"` が主役。戻り値のトークンを保存すれば解除もできる。

```python
cbid = path_var.trace_add("write", on_var_changed)
# 後で
path_var.trace_remove("write", cbid)
```

### 6) レイアウト（pack）
```python
frame.pack(fill="x")
entry.pack(side="left", fill="x", expand=True)
```
`pack` はざっくり配置。`fill="x"` は横方向に伸ばす、`expand=True` は余白を取りに行く。**同じ親**で `grid` と混在させないのが鉄則。

### 7) イベントループ
```python
root.mainloop()
```
GUI を生かす心臓部。これがないとウィンドウは出ない。

---

## 覚えておくと効くポイント

### StringVar と trace の合わせ技
- `set()` → 値が変わる → `write` が発火 → コールバックで副作用（バリデーション、ボタン活性、プレビュー更新）をまとめやすい
- コールバック内で同じ変数に再び `set()` すると**無限ループの種**。値比較して変化があるときだけ `set()` するなどの防御を入れる

### filedialog のバリエーション
- `askopenfilenames()` … 複数ファイル
- `asksaveasfilename()` … 保存先
- `askdirectory()` … フォルダ
いずれもキャンセル時は空/空コレクション。ガード必須。

### ttk（モダンウィジェット）
- 見た目が良い。`state("readonly")` で手編集禁止にできる
- テーマは `ttk.Style().theme_use("clam")` など

### pack vs grid
- **同じコンテナで混在しない**。この例は `frame` の中は `pack` 統一なのでOK。

### スレッドと after
- Tk の操作は**メインスレッド限定**。重い処理はスレッドで回し、UI更新は `root.after(0, ...)` で戻す

---

## よくある落とし穴
- `Tk()` を2回作る
- `StringVar()` を `Tk()` より前に作る
- バックグラウンドスレッドから直接 `set()` する
- `trace_add` の中で無自覚に再 `set()` してループ
- 同じ親で `pack` と `grid` を混ぜる

---

## 実務で効く拡張サンプル

### 1) ファイル選択で実行ボタンを活性化
```python
run_btn = ttk.Button(frame, text="実行", command=lambda: print("RUN"), state="disabled")
run_btn.pack(side="left", padx=6)

def on_var_changed(*_):
    p = path_var.get()
    run_btn.state(["!disabled"] if p else ["disabled"])
```

### 2) 存在チェック（手入力への防御）
```python
import os

def on_var_changed(*_):
    p = path_var.get()
    if p and not os.path.isfile(p):
        print("無効なパス:", p)
```

### 3) 複数ファイル
```python
def select_files():
    paths = filedialog.askopenfilenames(filetypes=(("CSV", "*.csv"), ("All", "*.*")))
    if paths:
        # 表示は連結、実処理は別にリスト保持する方が綺麗
        path_var.set(";".join(paths))
```

### 4) クラスベースにしてスケールさせる
```python
class App(ttk.Frame):
    def __init__(self, master):
        super().__init__(master, padding=12)
        self.pack(fill="x")
        self.path_var = tk.StringVar()
        self.cbid = self.path_var.trace_add("write", self.on_change)
        ttk.Entry(self, textvariable=self.path_var).pack(side="left", fill="x", expand=True)
        ttk.Button(self, text="参照", command=self.select_file).pack(side="left", padx=6)

    def destroy(self):
        # クリーンアップ（trace解除）
        self.path_var.trace_remove("write", self.cbid)
        super().destroy()

    def select_file(self):
        p = filedialog.askopenfilename()
        if p:
            self.path_var.set(p)

    def on_change(self, *_):
        print("変わった:", self.path_var.get())

root = tk.Tk()
App(root)
root.mainloop()
```

---

## まとめ（要点だけ）
- `StringVar` は UI とデータの**同期レイヤ**。`textvariable` に刺して双方向更新。
- `trace_add("write", ...)` は**変更検知のフック**。副作用はここで束ねる。
- `filedialog` は**同期的にパスを返す**。キャンセル分岐を忘れない。
- UI 操作は**メインスレッドのみ**。重い処理は `thread` + `after()`。
- レイアウトは**コンテナ単位で pack/grid を統一**。

必要なら、ドラッグ&ドロップ、設定ファイル保存/復元、ログ出力、バリデーション強化あたりも追記できる。



---

[知識・基礎](Knowledge) | [実践ガイド・早見表](Practice) | [テンプレート・再利用コード](Practice-Templates)
