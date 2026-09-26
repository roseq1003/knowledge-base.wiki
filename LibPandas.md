[Home](Home) › [Python](Python-Index)


# 🐼 pandas 基礎チートシート

Python のデータ解析ライブラリ **pandas** の基礎を、実務ですぐ使える最小セットに絞ってまとめました。コピペして試しやすいようにコード中心で構成しています。

> **前提**: 本チートシートは `pandas>=1.5` を想定しています。Excel 読み書きでは `openpyxl`/`xlrd` が必要になる場合があります。

---

## 1. インストール & インポート
```bash
pip install pandas
# Excel 読み書き（.xlsx）のため：
pip install openpyxl
# 旧.xls を読む場合：
pip install xlrd
```

```python
import pandas as pd
```

---

## 2. 基本オブジェクト
- **Series**: 1 次元のラベル付き配列
- **DataFrame**: 2 次元のラベル付き表データ（列=Series の集合）

```python
import pandas as pd

s = pd.Series([10, 20, 30], name="value")
df = pd.DataFrame({
    "name": ["Alice", "Bob", "Charlie"],
    "age": [24, 29, 31],
    "score": [88.5, 92.0, 79.5],
})
```

---

## 3. データ作成・読み込み・書き出し
### 3.1 作成
```python
# 辞書/リストから
pd.DataFrame({"A": [1,2], "B": [3,4]})
# 既存のDataFrameをコピー
new_df = df.copy()
```

### 3.2 CSV
```python
# 読み込み
sales = pd.read_csv("data/sales.csv")
# 文字コードや区切り、日付パース
sales = pd.read_csv(
    "data/sales.csv",
    encoding="utf-8",
    sep=",",
    parse_dates=["date"],
)

# 書き出し
sales.to_csv("out/sales_clean.csv", index=False, encoding="utf-8")
```

### 3.3 Excel
```python
# 読み込み（.xlsx）
orders = pd.read_excel("data/orders.xlsx", sheet_name="2024", engine="openpyxl")

# 書き出し
orders.to_excel("out/orders_out.xlsx", index=False, engine="openpyxl")
```

> 注意: `.xls` を読むときは `engine="xlrd"` を指定。

---

## 4. ざっと全体を見る
```python
df.head()      # 先頭5行
df.tail(3)     # 末尾3行
df.shape       # (行数, 列数)
df.columns     # 列名一覧
df.dtypes      # 各列の型

df.info()      # 欠損/非欠損・メモリなどの概要
df.describe()  # 数値列の要約統計量
```

---

## 5. 列・行の選択
```python
# 列の選択
ages = df["age"]           # Series
sub = df[["name", "score"]]  # DataFrame

# 行/列をラベルで（loc）
df.loc[0, "name"]          # 1行目name
rows = df.loc[0:2, :]       # スライス（終端含む）

# 行/列を位置で（iloc）
df.iloc[0, 0]
df.iloc[:3, 1:3]

# 条件フィルタ
adults = df[df["age"] >= 20]
name_has_b = df[df["name"].str.contains("b", case=False)]
```

---

## 6. 代入・列操作
```python
# 新しい列
df["passed"] = df["score"] >= 80

# 列の計算（ベクトル演算）
df["age_next_year"] = df["age"] + 1

# 列の型変換
df["age"] = df["age"].astype("int64")

# 列名変更
renamed = df.rename(columns={"score": "exam_score"})

# 列の削除
reduced = df.drop(columns=["age_next_year"])  # または df = df.drop(...)

# 並び替え
sorted_df = df.sort_values(["score", "age"], ascending=[False, True])
```

---

## 7. 欠損値（NaN）
```python
# 欠損の検出
mask = df["score"].isna()

# 欠損の除去
clean = df.dropna(subset=["score"])  # scoreがNaNの行を落とす

# 欠損の補完
filled = df.fillna({"score": df["score"].median()})
```

---

## 8. 集計・グループ化・ピボット
```python
# 基本統計
avg = df["score"].mean()

# groupby 集計
by_name = df.groupby("name", as_index=False)["score"].agg(["mean", "max", "count"]).reset_index()

# 複数キー
grp = df.groupby(["name", "passed"], as_index=False)["score"].mean()

# ピボット（行×列→値）
pivot = df.pivot_table(
    index="name",
    columns="passed",
    values="score",
    aggfunc="mean",
    fill_value=0,
)
```

---

## 9. 結合（merge / join / concat）
```python
# キーで内部結合（SQL の INNER JOIN）
users = pd.DataFrame({"id": [1,2], "name": ["Alice","Bob"]})
logs  = pd.DataFrame({"id": [1,1,2], "action": ["login","pay","login"]})
merged = users.merge(logs, on="id", how="inner")

# 左結合（LEFT JOIN）
left = users.merge(logs, on="id", how="left")

# 行方向に結合（縦に積む）
stacked = pd.concat([users, users], axis=0, ignore_index=True)

# 列方向に結合（横に並べる）
sided = pd.concat([users, logs.add_prefix("log_")], axis=1)
```

---

## 10. 日付時刻（datetime）
```python
# 文字列→datetime へ
sales["date"] = pd.to_datetime(sales["date"], format="%Y-%m-%d", errors="coerce")

# 日付成分
sales["year"] = sales["date"].dt.year
sales["month"] = sales["date"].dt.month
sales["day"] = sales["date"].dt.day

# リサンプリング（時系列）
# 例：日別データを月別合計へ
monthly = sales.set_index("date").resample("M")["amount"].sum().reset_index()
```

---

## 11. apply / map / 関数適用
```python
# 列に要素単位の関数を適用（Series.map / .apply）
df["name_len"] = df["name"].map(len)

# 行単位の処理（遅くなりがち。可能ならベクトル化を）
def judge(row):
    return row["score"] >= 80 and row["age"] >= 25

df["qualified"] = df.apply(judge, axis=1)
```

---

## 12. パフォーマンス小技
- **ベクトル化**（可能な限り `apply` より演算・ブールインデックスを使う）
- 型を適切に（`category`, `Int64`, `datetime64[ns]` など）
- 不要列は早めに `drop`、必要列だけ `usecols` で読み込む
- 大規模 CSV は `chunksize` で分割読み込み（ストリーミング）

```python
# 例：大きなCSVを分割して集計
it = pd.read_csv("big.csv", chunksize=200_000)
summary = []
for chunk in it:
    summary.append(chunk["amount"].sum())

total = sum(summary)
```

---

## 13. 可視化（最低限）
```python
import matplotlib.pyplot as plt

# Series や DataFrame には簡易プロットが付属
sales_by_month = monthly.set_index("date")["amount"]
sales_by_month.plot(kind="bar", figsize=(8,3))
plt.tight_layout(); plt.show()
```

---

## 14. よくある落とし穴
- **SettingWithCopyWarning**: 連鎖インデックスで代入すると発生。
  - 回避：明示的に `.loc` を使うか、`df = df.copy()` してから代入。
  ```python
  df.loc[df["age"] >= 20, "flag"] = True
  ```
- **型が object のまま**: 数値や日付は `to_numeric` / `to_datetime` で明示変換。
  ```python
  df["amount"] = pd.to_numeric(df["amount"], errors="coerce")
  df["date"] = pd.to_datetime(df["date"], errors="coerce")
  ```

---

## 15. 表示オプション（デバッグに便利）
```python
pd.set_option("display.max_rows", 100)
pd.set_option("display.max_columns", 50)
pd.set_option("display.width", 120)
```

---

## 16. pathlib と併用（実務で便利）
```python
from pathlib import Path
import pandas as pd

ROOT = Path.cwd()
DATA = ROOT / "data"

# 読み書き時に / 演算で結合
df = pd.read_csv(DATA / "input.csv")
df.to_csv(ROOT / "out" / "output.csv", index=False)
```

---

## 17. 参考テンプレ（前処理の雛形）
```python
import pandas as pd
from pathlib import Path

DATA = Path("data")
df = (
    pd.read_csv(DATA / "raw.csv")
      .rename(columns=str.lower)
      .pipe(lambda d: d.assign(date=pd.to_datetime(d["date"], errors="coerce")))
      .dropna(subset=["date"])  # 必須行のみ残す
)

# 集計例
daily = (df
    .groupby(df["date"].dt.date, as_index=False)["amount"]
    .sum()
    .sort_values("date")
)

daily.to_csv("out/daily.csv", index=False)
```

---

### 補足
- Excel 書き出しで書式制御や複数シートを書きたい場合は `ExcelWriter` を利用。
- 日本語カラム名でも問題なく扱えます（ただし属性アクセス `df.col` は避け、`df["列名"]` を推奨）。

---

必要に応じて、**グラフ可視化のサンプル集**や**時系列の季節調整**、**ピボット高度化**、**マージ戦略**なども追補できます。リクエストください！


---

[Pythonの目次](Python-Index) | [Pythonの実践](Python-Index#実践)
