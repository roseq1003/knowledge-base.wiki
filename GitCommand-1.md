[Home](Home) › [コマンド・操作の早見表](Practice-Reference)

# 🌱 Git コマンドまとめ（用途別）

このページでは、Git の主要なコマンドを
**「コマンド」「説明」「どんな時に使うか（Use Case）」**
の3点で整理しています。

---

# 📘 1. リポジトリ操作（Repository）

## ■ git init
```bash
git init
```
**説明**：新規 Git リポジトリを作成  
**どんな時に使う？**：フォルダを Git 管理したい時

---

## ■ git clone
```bash
git clone <url>
```
**説明**：リモートリポジトリをローカルに複製  
**どんな時に使う？**：GitHub のプロジェクトを落としたい時

---

# 📘 2. 変更の管理（Add / Commit）

## ■ git status
```bash
git status
```
**説明**：変更点・ステージ状況を確認  
**どんな時に使う？**：今の作業状態を把握したい時

---

## ■ git add
```bash
git add <file>
git add .
```
**説明**：変更ファイルをステージング  
**どんな時に使う？**：コミットに含めるファイルを選ぶ時

---

## ■ git commit
```bash
git commit -m "message"
```
**説明**：ステージされた変更をコミット  
**どんな時に使う？**：変更を確定して履歴に残したい時

---

## ■ git restore
```bash
git restore <file>
```
**説明**：ワークツリーの変更を破棄  
**どんな時に使う？**：「変更戻したい！」となった時

---

## ■ git restore --staged
```bash
git restore --staged <file>
```
**説明**：ステージングを取り消し  
**どんな時に使う？**：`git add` を取り消したい時

---

# 📘 3. 差分確認（Diff / Log）

## ■ git diff
```bash
git diff
```
**説明**：ローカルの変更差分を見る  
**どんな時に使う？**：何を変えたか視覚的にチェックしたい時

---

## ■ git diff --staged
```bash
git diff --staged
```
**説明**：ステージ済みの差分確認  
**どんな時に使う？**：コミット前に内容を確認したい時

---

## ■ git log
```bash
git log
```
**説明**：コミット履歴を見る  
**どんな時に使う？**：過去の変更を確認・調査したい時

---

## ■ git log --oneline --graph
```bash
git log --oneline --graph
```
**説明**：簡易ログ（枝分かれを視覚化）  
**どんな時に使う？**：ブランチ構造を一目で見たい時

---

# 📘 4. ブランチ操作（Branch）※ switch 統一

## ■ git branch
```bash
git branch
```
**説明**：ブランチ一覧を表示  
**どんな時に使う？**：今あるブランチを確認したい時

---

## ■ git branch <name>
```bash
git branch new-feature
```
**説明**：新しいブランチを作成（作成のみで切替はしない）  
**どんな時に使う？**：ブランチだけ先に作っておきたい時

---
## ■ git branch -m <name>
```bash
git branch -m gui-feature
```
**説明**：ブランチ名変更<br>
**どんな時に使う？**：ブランチ名変更したいとき。
※ ローカルのブランチ名を変更してプッシュしたら、リモートのほうはブランチが増えるため不必要な場合は削除する。
```
git push origin --delete old-branch-name
```

---

## ■ git switch <branch>（推奨）
```bash
git switch main
```
**説明**：指定ブランチへ切り替え（`checkout` より安全で分かりやすい）  
**どんな時に使う？**：普段のブランチ切替は基本これ

---

## ■ git switch -c <new-branch>（作成＋切替：推奨）
```bash
git switch -c fix/local-operation
```
**説明**：新しいブランチを作成して、そのまま切り替える  
**どんな時に使う？**：main から修正ブランチを切って作業を始める時

---

## ■ git merge
```bash
git merge new-feature
```
**説明**：別ブランチの内容を取り込む  
**どんな時に使う？**：開発完了したブランチを main に統合する時

---

## ■ git merge --no-ff（初心者おすすめ）
```bash
git merge --no-ff fix/local-operation
```
**説明**：fast-forward 可能でも必ずマージコミットを作る（作業のまとまりを残す）  
**どんな時に使う？**：
- 「この修正を取り込んだ」記録を履歴に残したい時
- 後から追跡しやすくしたい時（事故が少ない）

---

## ■ git rebase
```bash
git rebase main
```
**説明**：履歴を上書き（積み直し）して整理  
**どんな時に使う？**：履歴を綺麗にしたい時（中級者向け）

---

### ※ 参考：git checkout <branch>（旧形式 / 互換用）
```bash
git checkout new-feature
```
**説明**：指定ブランチへ切り替え（旧コマンド）  
**どんな時に使う？**：古い記事・スクリプト・チュートリアルで見かけた時の読み替え用  
**読み替え**：
- `git checkout <branch>` → `git switch <branch>`
- `git checkout -b <new>` → `git switch -c <new>`

---

# 📘 5. リモート操作（Remote / Push / Pull / Fetch）

## ■ git remote add
```bash
git remote add origin <url>
```
**説明**：リモートリポジトリを登録  
**どんな時に使う？**：GitHub と紐付ける時  
**他**：  
remote = `.git/config` に保存された URL のニックネーム  
✔ GitHub と常に接続しているわけではない  
✔ ただの“住所録”であり、push/pull するときに参照されるだけ  
✔ clone すると自動で origin が登録される  
✔ remote が存在するだけでは何も起きない（push されない）  

---

## ■ git fetch（pull との違いを理解する用）
```bash
git fetch origin
```
**説明**：リモートの最新情報（ブランチやコミット）だけ取得する（ローカル作業ブランチには反映しない）  
**どんな時に使う？**：
- いきなりマージしたくないので、まず状況だけ更新して確認したい時
- `origin/main` を最新にして差分を見たい時

**補足（超重要）**：
- `git fetch`：取得だけ（安全）
- `git pull` ：取得 + 反映（fetch + merge もしくは rebase）

---

## ■ git push
```bash
git push origin main
```
**説明**：ローカルのコミットをリモートへ送る  
**どんな時に使う？**：GitHub にコードを上げる時

---

## ■ git push -u（初回だけ）
```bash
git push -u origin fix/local-operation
```
**説明**：初回 push 時に upstream（追跡先）を設定する  
**どんな時に使う？**：新しく作ったブランチを最初にリモートへ上げる時  
**補足**：以降は `git push` だけで同じ宛先に push できる

---

## ■ git pull
```bash
git pull origin main
```
**説明**：リモートの変更を取得＆マージ（または rebase）  
**どんな時に使う？**：
- Github からコードを引っ張るとき
- **MR をマージした後に、ローカルの main を最新に更新したい時（重要）**

---

## ■ git pull --rebase（任意・中級寄り）
```bash
git pull --rebase origin main
```
**説明**：取得後に rebase で反映し、履歴を直線的にする  
**どんな時に使う？**：履歴をなるべく一直線にしたい時  
**注意**：慣れるまでは通常の `git pull` でOK

---

# 📘 6. ブランチの後片付け（削除）

## ■ git branch -d（ローカル削除：マージ済み）
```bash
git branch -d fix/local-operation
```
**説明**：マージ済みのブランチを削除する（安全）  
**どんな時に使う？**：修正が main に取り込まれて不要になった時

---

## ■ git branch -D（ローカル強制削除：未マージでも）
```bash
git branch -D fix/local-operation
```
**説明**：未マージでも強制削除する  
**どんな時に使う？**：ブランチを捨てたい時（復旧が面倒になる可能性あり）

---

## ■ git push origin --delete（リモートブランチ削除）
```bash
git push origin --delete fix/local-operation
```
**説明**：リモート側のブランチを削除する  
**どんな時に使う？**：MR がマージ済みで、リモートブランチも片付けたい時

---

# 📘 7. （備忘録）GitLab・一人開発の推奨運用フロー

> 方針：**main は安定版（触らない）／作業は fix ブランチ／GitLab MR で merge commit（--no-ff）**

## ■ 0) 状態確認（作業前に安心）
```bash
git status
git branch
git remote -v
```
**説明**：状態とブランチとリモート設定を確認  
**どんな時に使う？**：作業開始時に「いまどこ？」を把握したい時

---

## ■ 1) main を最新にする（基地を最新化）
```bash
git switch main
git pull origin main
```
**説明**：main を最新に同期する（main には直接コミットしない）  
**どんな時に使う？**：新しい作業を始める前、MR をマージした後

---

## ■ 2) 修正ブランチで作業（fix/xxx）
```bash
git switch -c fix/<修正名>
# 既にあるなら:
# git switch fix/<修正名>
```
**説明**：main から修正用ブランチを切って作業する  
**どんな時に使う？**：バグ修正や小さな改善を安全に進めたい時

---

## ■ 3) コミットしてリモートへ
```bash
git add -A
git commit -m "fix: <修正内容>"
git push -u origin fix/<修正名>
```
**説明**：修正を確定→GitLab にブランチを上げる  
**どんな時に使う？**：MR を作って main に取り込みたい時

---

## ■ 4)（任意）作業中に main の更新を取り込む
### A) merge（初心者向け・安全）
```bash
git fetch origin
git merge origin/main
```

### B) rebase（履歴を直線化したい時）
```bash
git fetch origin
git rebase origin/main
```

**説明**：main 側の変更を fix ブランチへ取り込む  
**どんな時に使う？**：作業が長引いて main が進んでしまった時、コンフリクトを小さく保ちたい時  
**おすすめ**：まずは A（merge）でOK

---

## ■ 5) GitLab で Merge Request → merge commit でマージ
**説明**：GitLab 上で MR を作成し、マージ方法は **Merge commit（--no-ff）** を選ぶ  
**どんな時に使う？**：安全に main へ取り込みたい時（作業のまとまりが残る）

---

## ■ 6) マージ後、ローカル main を最新に同期
```bash
git switch main
git pull origin main
```
**説明**：GitLab でマージした内容を手元に反映  
**どんな時に使う？**：マージ後の最新状態で動作確認したい時

---

# 📘 8. 差分の見方（ブランチ比較）

## ■ git diff main...fix/<修正名>（ブランチ間の変更を確認）
```bash
git diff main...fix/<修正名>
```
**説明**：main から見て、fix ブランチで何が変わったか確認  
**どんな時に使う？**：MR を作る前・レビュー代わりに確認したい時

---

## ■ git log main..fix/<修正名>（fix 側の追加コミット一覧）
```bash
git log main..fix/<修正名> --oneline
```
**説明**：fix ブランチにだけ存在するコミットを一覧表示  
**どんな時に使う？**：取り込まれるコミットをざっと確認したい時

---

# ✅ 最重要まとめ（超短縮）

- **main：安定版。直接コミットしない**
- **fix/*：作業場所**
- **GitLab：MR → Merge commit（--no-ff）で main に取り込み**
- **マージ後：main を pull して最新化**
- **終わったブランチ：削除して整理**


---

[知識・基礎](Knowledge) | [実践ガイド・早見表](Practice)
