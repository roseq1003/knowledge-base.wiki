# yfinance 完全ガイド

`yfinance` は Yahoo! ファイナンスから株価データを簡単に取得できる Python ライブラリです。  
株価、出来高、財務情報、企業情報などを Pandas DataFrame で扱えます。

---

## 📦 インストール

```bash
pip install yfinance
1. 基本的な使い方
python
Copy code
import yfinance as yf

ticker = yf.Ticker("AAPL")  # Apple の銘柄情報

df = ticker.history(period="1y")  # 過去1年の株価データ
print(df)
返される DataFrame の列：

Open

High

Low

Close

Volume

Dividends

Stock Splits

2. よく使うオプション一覧
✔ period（取得期間）
値	説明
"1d"	1日
"5d"	5日
"1mo"	1ヶ月
"3mo"	3ヶ月
"6mo"	6ヶ月
"1y"	1年
"5y"	5年
"max"	取得可能な最大期間

例：

python
Copy code
df = ticker.history(period="5y")
✔ start / end を使った期間指定
python
Copy code
df = ticker.history(start="2020-01-01", end="2024-01-01")
✔ interval（足の指定）
interval	内容
"1m"	1分足
"2m"	2分足
"5m"	5分足
"1h"	1時間足
"1d"	日足
"1wk"	週足
"1mo"	月足

例：

python
Copy code
df = ticker.history(period="1mo", interval="1h")
3. 企業情報の取得
python
Copy code
info = ticker.info
print(info["longName"])
print(info["sector"])
print(info["marketCap"])
取得できる情報の例：

企業名

セクター

業種

時価総額

PER / EPS

従業員数

配当利回り

企業説明文

4. 財務データの取得
✔ 損益計算書（Income Statement）
python
Copy code
ticker.financials
✔ 貸借対照表（Balance Sheet）
python
Copy code
ticker.balance_sheet
✔ キャッシュフロー計算書（Cash Flow）
python
Copy code
ticker.cashflow
5. 複数銘柄の株価をまとめて取得
python
Copy code
import yfinance as yf

df = yf.download(["AAPL", "MSFT", "GOOG"], period="1y")
print(df)
戻り値の構造は：

markdown
Copy code
            Close
            AAPL   MSFT   GOOG
2023-01-01  ...
6. 株価チャートの描画
python
Copy code
import yfinance as yf
import matplotlib.pyplot as plt

ticker = yf.Ticker("AAPL")
df = ticker.history(period="1y")

df["Close"].plot()
plt.title("AAPL Close Price")
plt.show()
7. 日本株の取得方法
.T をつけるだけ！

日本株	ティッカー
トヨタ	7203.T
任天堂	7974.T
ソフトバンクG	9984.T

例：

python
Copy code
yf.Ticker("7203.T").history(period="1y")
8. よくあるエラーと対策
❌ 日本株が取れない
➡ ✔ .T を付ける
➡ ✔ interval を広げる（1分足不可の銘柄がある）

❌ Rate Limit（アクセス制限）
対策：

まとめて yf.download() を使う

アクセス頻度を下げる

期間 or interval を広げる

9. よく使う便利コードまとめ
✔ 移動平均線を追加
python
Copy code
df["SMA20"] = df["Close"].rolling(20).mean()
df["SMA50"] = df["Close"].rolling(50).mean()
✔ ボリンジャーバンド
python
Copy code
df["MA"] = df["Close"].rolling(20).mean()
df["STD"] = df["Close"].rolling(20).std()
df["Upper"] = df["MA"] + df["STD"] * 2
df["Lower"] = df["MA"] - df["STD"] * 2
✔ 今日の株価だけ取得
python
Copy code
price = ticker.history(period="1d")["Close"][0]
10. まとめ
Ticker("銘柄") で銘柄データにアクセス

.history() が最重要：株価データ取得

.info：企業情報

.financials：財務情報

yf.download()：複数銘柄まとめて取得（高速！）

日本株は ティッカー + .T

