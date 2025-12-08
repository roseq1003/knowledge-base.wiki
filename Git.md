# 🌱 Git コマンドまとめ（用途別）

このページでは、Git の主要なコマンドを  
**「コマンド」「説明」「どんな時に使うか（Use Case）」**  
の3点で整理しています。

---

# 📘 1. リポジトリ操作（Repository）

## ■ git init
```
git init
```
**説明**：新規 Git リポジトリを作成  
**どんな時に使う？**：フォルダを Git 管理したい時

---

## ■ git clone
```
git clone <url>
```
**説明**：リモートリポジトリをローカルに複製  
**どんな時に使う？**：GitHub のプロジェクトを落としたい時

---

# 📘 2. 変更の管理（Add / Commit）

## ■ git status
```
git status
```
**説明**：変更点・ステージ状況を確認  
**どんな時に使う？**：今の作業状態を把握したい時

---

## ■ git add
```
git add <file>
git add .
```
**説明**：変更ファイルをステージング  
**どんな時に使う？**：コミットに含めるファイルを選ぶ時

---

## ■ git commit
```
git commit -m "message"
```
**説明**：ステージされた変更をコミット  
**どんな時に使う？**：変更を確定して履歴に残したい時

---

## ■ git restore
```
git restore <file>
```
**説明**：ワークツリーの変更を破棄  
**どんな時に使う？**：「変更戻したい！」となった時

---

## ■ git restore --staged
```
git restore --staged <file>
```
**説明**：ステージングを取り消し  
**どんな時に使う？**：`git add` を取り消したい時

---

# 📘 3. 差分確認（Diff / Log）

## ■ git diff
```
git diff
```
**説明**：ローカルの変更差分を見る  
**どんな時に使う？**：何を変えたか視覚的にチェックしたい時

---

## ■ git diff --staged
```
git diff --staged
```
**説明**：ステージ済みの差分確認  
**どんな時に使う？**：コミット前に内容を確認したい時

---

## ■ git log
```
git log
```
**説明**：コミット履歴を見る  
**どんな時に使う？**：過去の変更を確認・調査したい時

---

## ■ git log --oneline --graph
```
git log --oneline --graph
```
**説明**：簡易ログ（枝分かれを視覚化）  
**どんな時に使う？**：ブランチ構造を一目で見たい時

---

# 📘 4. ブランチ操作

## ■ git branch
```
git branch
```
**説明**：ブランチ一覧を表示  
**どんな時に使う？**：今あるブランチを確認したい時

---

## ■ git branch <name>
```
git branch new-feature
```
**説明**：新しいブランチを作成  
**どんな時に使う？**：機能ごとに作業を分けたい時

---

## ■ git checkout <branch>
```
git checkout new-feature
```
**説明**：指定ブランチへ切り替え  
**どんな時に使う？**：作業ブランチを変えたい時

---

## ■ git switch <branch>
```
git switch main
```
**説明**：checkout の新形式（安全）  
**どんな時に使う？**：ブランチ切替をシンプルにしたい時（推奨）

---

## ■ git merge
```
git merge new-feature
```
**説明**：別ブランチの内容を取り込む  
**どんな時に使う？**：開発完了したブランチを main に統合する時

---

## ■ git rebase
```
git rebase main
```
**説明**：履歴を上書きして整理  
**どんな時に使う？**：履歴を綺麗にしたい時（中級者向け）

---

# 📘 5. リモート操作（Remote / Push / Pull）

## ■ git remote add
```
git remote add origin <url>
```
**説明**：リモートリポジトリを登録  
**どんな時に使う？**：GitHub と紐付ける時
**他**：  
remote = .git/config に保存された URL のニックネーム  
✔ GitHub と常に接続しているわけではない  
✔ ただの“住所録”であり、push/pull するときに参照されるだけ  
✔ clone すると自動で origin が登録される  
✔ remote が存在するだけでは何も起きない（push されない）  

---

## ■ git push
```
git push origin main
```
**説明**：ローカルのコミットをリモートへ送る  
**どんな時に使う？**：GitHub にコードを上げる時

---

## ■ git pull
```
git pull origin main
```
**説明**：リモートの変更を取得＆マージ  
**どんな時に使う？**：Github からコードを引っ張るとき
