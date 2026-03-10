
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

これが tkinter の基礎まとめ。
実装の構造化、複数画面、Canvas の描画、クラスベースの GUI 設計あたりも必要なら追記できる。
