[Home](Home) › [開発・設計](Development-Index)


# UI を用いたシステム開発の基本（図解つき・初心者向け）

> 対象：初学者／業務システムのUI設計に関わる方
> 目的：フロー → UI → データ → 実装 の順で迷わず進めるための基礎

## 0. 全体像（ロードマップ）
```mermaid
flowchart LR
    A[業務フローの整理] --> B[画面遷移の設計]
    B --> C[UIワイヤーフレーム]
    C --> D[UIプロトタイプ]
    D --> E[データ項目&API定義]
    E --> F[実装]
    F --> G[テスト]
    G --> H[リリース&運用]
    H -- 改善 --> A
```

## 1. 業務フローが最初の理由
業務の流れが曖昧だと UI が破綻しやすく、作り直しコストが増えるため。

### 例：QAのクレーム対応フロー
```mermaid
flowchart TD
    R[不具合連絡] --> C1[一次切り分け]
    C1 --> M[現場調査]
    C1 --> D[設計調査]
    C1 --> S[仕入先調査]
    M --> CA[原因特定]
    D --> CA
    S --> CA
    CA --> CP[是正処置]
    CP --> AP[顧客回答]
    AP --> CL[クローズ]
```

## 2. 画面遷移図
```mermaid
flowchart LR
    A[ダッシュボード] --> B[クレーム登録]
    A --> C[案件一覧]
    C --> D[案件詳細]
    D --> E[編集]
    D --> F[承認申請]
    F --> G[承認(権限者)]
```

## 3. UIワイヤーフレーム（例）
```
+------------------------------------------------------------+
| [案件詳細] (#12345)        状態: 承認待ち                  |
+--------------------+---------------------------------------+
| 基本情報           | 顧客名: ＿＿＿＿＿＿＿＿＿＿＿＿     |
| ・案件番号         | 件名  : ＿＿＿＿＿＿＿＿＿＿＿＿     |
| ・発生日           | 現象  : [テキスト複数行]             |
+--------------------+---------------------------------------+
| 原因/対策         | 一時対策: [テキスト]                  |
| ・原因分類         | 恒久対策: [テキスト]                  |
+--------------------+---------------------------------------+
| 添付/履歴          コメント入力欄                          |
| [ファイル追加]     [履歴表示]  [コメント送信]              |
+------------------------------------------------------------+
```

## 4. データ項目定義（例）
| 項目 | 型 | 必須 | バリデーション |
|---|---|---|---|
| title | 文字列 | 必須 | 1-100文字 |
| customer | 文字列 | 必須 | マスタ一致 |
| occurred_at | 日時 | 必須 | 過去〜現在 |
| phenomenon | 長文 | 必須 | 1-1000文字 |
| status | 列挙 | 必須 | draft/pending/approved |

## 5. UI要件定義テンプレート
```
# 画面名：
## 目的：
## 主シナリオ：
## 入出力：
## 権限：
## 完了条件：
```

## 6. NG例
| NG例 | 問題点 | 改善例 |
|---|---|---|
| フロー無しでUI設計 | 後戻り発生 | まず業務フローを描く |
| 1画面に詰め込み | 操作性低下 | 1画面1目的に分割 |
| ボタン配置バラバラ | 誤操作の原因 | 右下に主ボタン統一 |

## 7. UIレビュー チェックリスト
```
- 目的は1文で言えるか？
- 主操作は目立つ位置か？
- 入力チェックは明確か？
- 権限と表示が一致しているか？
- 状態遷移は限定されているか？
```

## 8. UIがある場合のフォルダ構成
# Tkinter アプリ開発時のフォルダ構成ガイド

## 結論
**`main.py` は起動専用にする。**  
Tkinter のウィジェット定義や画面構成は **別モジュールに分離** すると保守しやすい。

---

## 8.1. 最小構成（小規模アプリ向け）

```
your_app/
├─ app/
│  ├─ __init__.py
│  ├─ ui.py          # Tkinterの画面（FrameやAppクラス）を定義
│  ├─ logic.py       # ビジネスロジックやデータ処理
│  ├─ utils.py       # 共通ユーティリティ
│  └─ resources/
│     ├─ icons/
│     └─ styles/
├─ main.py            # エントリポイント
├─ requirements.txt
└─ tests/
```

---

## main.py（起動専用）

```python
from app.ui import App

def main():
    app = App()
    app.mainloop()

if __name__ == "__main__":
    main()
```

---

## ui.py（UI定義）

```python
import tkinter as tk
from tkinter import ttk
from .logic import add_numbers

class App(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("サンプルアプリ")
        self.geometry("360x160")
        self._build()

    def _build(self):
        self.var_a = tk.StringVar()
        self.var_b = tk.StringVar()
        self.var_result = tk.StringVar(value="結果がここに表示されます")

        frm = ttk.Frame(self, padding=12)
        frm.pack(fill="both", expand=True)

        ttk.Label(frm, text="A").grid(row=0, column=0, sticky="w")
        ttk.Entry(frm, textvariable=self.var_a, width=12).grid(row=0, column=1)

        ttk.Label(frm, text="B").grid(row=1, column=0, sticky="w")
        ttk.Entry(frm, textvariable=self.var_b, width=12).grid(row=1, column=1)

        ttk.Button(frm, text="加算", command=self.on_add).grid(row=2, column=0, columnspan=2, pady=6)
        ttk.Label(frm, textvariable=self.var_result).grid(row=3, column=0, columnspan=2, sticky="w")

        for i in range(2):
            frm.columnconfigure(i, weight=1)

    def on_add(self):
        try:
            a = float(self.var_a.get())
            b = float(self.var_b.get())
            self.var_result.set(f"結果: {add_numbers(a, b)}")
        except ValueError:
            self.var_result.set("数値を入力してください")
```

---

## logic.py（UIと独立）

```python
def add_numbers(a: float, b: float) -> float:
    return a + b
```

---

## 8.2. 中規模〜大規模アプリの場合（MV*風）

```
your_app/
├─ app/
│  ├─ app.py              # Tk() 作成・画面遷移
│  ├─ views/              # 各画面
│  ├─ controllers/        # UIイベント処理
│  ├─ models/             # 状態・データ
│  ├─ services/           # ファイル・API・DB
│  ├─ utils/              # 共通処理
│  └─ resources/          # リソース
└─ main.py
```

---

## 8.3. よくある疑問とベストプラクティス

### ◆ main.py に何を書く？
**起動だけ。**  
UIやロジックを詰め込まない。

### ◆ リソースパスの扱い（PyInstaller対応）

```python
import sys, os

def resource_path(*parts: str) -> str:
    base = getattr(sys, "_MEIPASS", os.path.dirname(os.path.dirname(__file__)))
    return os.path.join(base, "app", "resources", *parts)
```

### ◆ 設定ファイル
`resources/config.toml` のようにして読み込む。

### ◆ テスト
UI依存部分は極力減らし、`models` / `services` / `logic` を pytest で検証。

### ◆ 配布
例：PyInstaller
```
pyinstaller -F -w your_app/main.py --add-data "app/resources;app/resources"
```

---

## 8.4. 用途別テンプレ

## 最小テンプレ
```
your_app/
├─ app/
│  ├─ ui.py
│  └─ logic.py
└─ main.py
```

## 拡張テンプレ
```
your_app/
├─ app/
│  ├─ app.py
│  ├─ views/
│  ├─ controllers/
│  ├─ services/
│  ├─ models/
│  ├─ utils/
│  └─ resources/
└─ main.py
```

---

# どの構成を選ぶべき？

- **画面1〜2、機能少ない** → 最小構成  
- **画面数増える・ファイル処理やDB含む** → MV*構成

川野さんのプロジェクト（パーティクルモニタ＋CSV解析＋通知など）であれば、  
**UI・解析ロジック・サービスを分離する拡張構成**が長期運用に相性いいです。





---

[開発・設計の目次](Development-Index) | [開発・設計の実践](Development-Index#実践)
