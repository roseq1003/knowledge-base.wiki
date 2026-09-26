[Home](Home) › [VSCode](VSCode-Index)

# ✨ VS Code ショートカット豪華版（Windows向け）
Python / Markdown / Git をよく使う人のための **実戦チートシート**  
（KBD表記は VS Code 既定。日本語キーボードは「半角/全角」「かな」などの影響あり）

---

## 🧭 まずは“土台の10個” — これだけで爆速
- **ファイル移動**: `Ctrl + P`
- **検索（これ忘れてたやつ！）**: `Ctrl + F`
- **置換**: `Ctrl + H`
- **ワークスペース検索**: `Ctrl + Shift + F`
- **コマンドパレット**: `Ctrl + Shift + P`
- **サイドバー表示切替**: `Ctrl + B`
- **ターミナル表示/隠す**: `Ctrl + ``
- **行コピー**: `Alt + Shift + ↓`
- **同じ単語を順番に選択**: `Ctrl + D`
- **フォーマット**: `Shift + Alt + F`

---

## 🐍 Python 開発の神速操作

### ▶ 実行＆デバッグ
- **現在のファイルを実行（デバッグなし）**: `Ctrl + F5`
- **デバッグ実行**: `F5`
- **ステップ実行**: `F10`（Over） / `F11`（Into） / `Shift + F11`（Out）
- **ブレークポイント切替**: `F9`
- **デバッグコンソールにフォーカス**: `Ctrl + Shift + Y`

### 🧠 ナビ＆コード理解
- **定義へジャンプ**: `F12`
- **Peek 定義（インラインで覗く）**: `Alt + F12`
- **参照の検索**: `Shift + F12`
- **前の場所 / 次の場所**: `Alt + ←` / `Alt + →`
- **シンボル検索**: `Ctrl + Shift + O`

### ✏ 編集の時短
- **行コピー**: `Alt + Shift + ↓ / ↑`
- **行の入れ替え移動**: `Alt + ↓ / ↑`
- **マルチカーソル（単語ごとに追加）**: `Ctrl + D`（連打で次々）
- **矩形選択（箱選択）**: `Shift + Alt + ドラッグ` or `Ctrl + Shift + Alt + ↑/↓`
- **クイック修正（電球アクション）**: `Ctrl + .`
- **リネーム（安全一括）**: `F2`
- **インポート整理**: コマンドパレット → “Organize Imports”（お好みでショトカ割当推奨）
- **フォーマット**: `Shift + Alt + F`

### 🧪 Jupyter（.ipynb / Python拡張）
- **セル実行**: `Shift + Enter`
- **セル下に挿入**: `Ctrl + Alt + ↓`
- **すべてのセルを実行**: コマンドパレット → “Run All”

> **TIP**: `settings.json` で Black/ruff を有効化して保存時フォーマットにすると幸せ。

---

## ✍️ Markdown 執筆を“視覚×速度”で最適化

### 👀 プレビュー
- **プレビュー（同一タブ）**: `Ctrl + Shift + V`
- **横分割プレビュー**: `Ctrl + K` → `V`
- **アウトライン（見出しでジャンプ）**: `Ctrl + Shift + O`

### ⌨ 文字装飾 & 編集
- **太字**: `Ctrl + B`
- **斜体**: `Ctrl + I`
- **チェックリスト**: マルチカーソルで行頭に `- [ ] ` を一括入力
- **テーブル行の入替**: `Alt + ↑ / ↓`（行単位編集が素早い）
- **見出し昇降格**: 行頭の `#` を増減（マルチカーソルが有効）

### 🔎 検索の実務テク（MD でも共通）
- **検索**: `Ctrl + F`（Enter/Shift+Enterで次/前）
- **正規表現検索**: `Ctrl + F` → `.*` をON
- **置換**: `Ctrl + H`
- **複数ファイル置換**: `Ctrl + Shift + F` → `Ctrl + H`

> **TIP**: 目次生成は拡張（Markdown All in One）が便利。`Alt + Shift + F` で整形（設定次第）。

---

## 🧩 Git 作業を“エディタ完結”で

### 📂 ソース管理
- **SCMビューへ**: `Ctrl + Shift + G`
- **差分プレビューを開く**: SCMで対象ファイルを Enter
- **差分の前後移動**: `F7` / `Shift + F7`
- **コミット**: メッセージ欄で `Ctrl + Enter`
- **ステージング（選択行/塊）**: エディタの差分ガターからクリック（キーボード派はコマンドパレット）

### 🔀 よくあるフロー
1. `Ctrl + Shift + G`（変更確認）
2. 必要な変更をステージ
3. メッセージ入力 → `Ctrl + Enter`（コミット）
4. コマンドパレット → **“Git: Push”**

> **TIP**: `sourceControl.inputBox.enabled` を ON にしておくとコミットが捗る。  
> Rebase/Amend/Commit Signed-off-by などはコマンドパレットから操作。

---

## 🔍 検索・置換—“Ctrl + F”完全強化版

### 単一ファイル
- **検索**: `Ctrl + F`（次へ `Enter` / 前へ `Shift + Enter`）
- **正規表現**: 検索ボックス右の `.*` をON  
  例）行末の空白除去: 検索 `\s+$` → 置換空欄 → “すべて置換”
- **大文字/小文字/単語単位**: 検索ボックス右の `Aa` / `ab` をON

### 複数ファイル（ワークスペース）
- **検索**: `Ctrl + Shift + F`
- **置換**: `Ctrl + Shift + F` → `Ctrl + H`
- **除外/対象指定**: 検索欄のフィルタで `!**/dist/**` や `*.md` など

> **神ワザ**: 検索結果の各行にフォーカスして `Enter` で即ジャンプ → `Alt + ←` で戻る。

---

## 🪄 ナビゲーション全般

- **ファイルジャンプ（名前あいまい検索）**: `Ctrl + P`
  - 例）`@` でシンボル、`#` で最近、`:` で行番号、`?` でヘルプ
- **定義/宣言/型定義**: `F12` / `Alt + F12`（Peek） / `Ctrl + F12`
- **前へ / 次へ 戻る進む**: `Alt + ← / →`
- **エディタ分割**: `Ctrl + \`
- **分割間移動**: `Ctrl + 1/2/3...`

---

## ⌨ マルチカーソル & セレクション技（職人芸）

- **同単語を増やす**: `Ctrl + D`（連打）
- **すべての一致を選択**: `Ctrl + Shift + L`
- **行末まで選択**: `Shift + End`
- **行頭まで選択**: `Shift + Home`
- **矩形選択（列選択）**: `Shift + Alt + ドラッグ` or `Ctrl + Shift + Alt + ↑/↓`
- **行/塊の整列**: 複数選択して `Tab` / `Shift + Tab`

---

## 🧰 ターミナル＆タスク

- **表示/隠す**: `Ctrl + ```
- **新規ターミナル**: `Ctrl + Shift + ```
- **ターミナル間移動**: `Ctrl + PageUp / PageDown`
- **選択文字列をターミナルへ送信**: 右クリック or コマンド “Run Selected Text in Active Terminal”
- **ビルド/タスク**: `Ctrl + Shift + B`

> **TIP**: “Python: Select Interpreter” で仮想環境を固定してから使うと事故が減る。

---

## 🧱 折りたたみ（フォールディング）

- **現在のブロックを折りたたむ/展開**: `Ctrl + Shift + [` / `Ctrl + Shift + ]`
- **すべて折りたたむ**: `Ctrl + K` → `Ctrl + 0`
- **すべて展開**: `Ctrl + K` → `Ctrl + J`

---

## 🛠 仕上げのカスタマイズ（即効性が高い）

### 保存時フォーマット & インポート整理
`settings.json`（ユーザー or ワークスペース）例：
```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.organizeImports": "explicit"
  },
  "python.analysis.typeCheckingMode": "basic"
}

---

[VSCodeの目次](VSCode-Index) | [VSCodeの実践](VSCode-Index#実践)
