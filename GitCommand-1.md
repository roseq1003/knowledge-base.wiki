[Home](Home) › [Git](Git-Index)

# 🌱 Git コマンドまとめ（用途別）

このページでは、Git の主要なコマンドを
**「コマンド」「説明」「どんな時に使うか（Use Case）」**
の3点で整理しています。

READMEの同期で困った場合は、[GitHubでREADMEを直接編集した後の競合解決](#readme-conflict)を参照する。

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

## ■ git merge --no-ff（merge使いたいときに迷ったらおすすめ）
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
# 作業ブランチにいることと、未コミットの変更がないことを確認
git status
git branch --show-current
git fetch origin
git rebase origin/main
```

**説明**：現在のブランチ側のコミットを、指定した基点の後ろへ順に適用し直す。たとえば作業ブランチにいる状態なら、その作業を最新の `origin/main` の後ろに積み直す。mainに作業ブランチをマージする操作ではない。

**どんな時に使う？**：まだ共有していないローカルのコミットに、GitHub側の更新を取り込みたい時。分岐した履歴を直線にできるが、同じ箇所の変更は手動での競合解決が必要になる。

```text
前：A---B---R       origin/main
         \
          L1---L2  作業ブランチ

後：A---B---R---L1'---L2'  作業ブランチ
           ^
           origin/main
```

RはGitHub側の更新、L1・L2は手元の変更である。適用し直したL1'・L2'はコミットIDが変わる。`git rebase main` が基点にするのはローカルのmainであり、GitHubの最新版とは限らない。`fetch` のあとで `origin/main` を指定すると、取得したリモートの状態を基点にできる。

**mergeとの使い分け**：

| 方法 | 履歴の扱い | 主な使いどころ |
| --- | --- | --- |
| rebase | 自分側のコミットを作り直して積み直す | 未pushの個人作業 |
| merge | 既存コミットを保ち、分岐時はマージコミットで統合する | 共有済みのブランチ |

**競合したら**：ファイルを編集して正しい内容にする → `git add <ファイル>` → `git rebase --continue`。途中で取りやめる場合は `git rebase --abort`。具体例は下の[README競合の解決手順](#readme-conflict)を参照する。

参考：[Git公式：rebase](https://git-scm.com/docs/git-rebase)。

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

## ■ git pull --rebase

```bash
# main上で、未コミットの変更がない場合
git pull --rebase origin main
```

**説明**：リモートのmainを取得し、現在のブランチのコミットをその後ろに積み直す。基本的な使い方は `git fetch origin` → `git rebase origin/main` をまとめたものである。

**どんな時に使う？**：GitHubでREADMEを更新した後、手元にも未pushのコミットがあり、両方の変更を取り込みたい時。

**注意**：このコマンドはmainへ自動で切り替えるものではない。作業ブランチで実行すれば、その作業ブランチを更新する。競合時は通常のrebaseと同じく、修正・add・`git rebase --continue` で進める。

引数なしの `git pull` の統合方式は設定にも依存する。目的に応じて方式を明示すると分かりやすい。

| コマンド | 動作 |
| --- | --- |
| `git pull --ff-only origin main` | 履歴が分岐していなければ進める。分岐していれば停止する |
| `git pull --rebase origin main` | 取得してrebaseする |
| `git pull --no-rebase origin main` | 取得してmergeする |

参考：[Git公式：pull](https://git-scm.com/docs/git-pull)。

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
**おすすめ**：まずは A（merge）でOK。Bは未共有のコミットを積み直す場合に使う。競合時の続行・中止は[README競合の解決手順](#readme-conflict)を参照する。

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

<a id="readme-conflict"></a>

# 📘 9. GitHubでREADMEを直接編集した後の競合解決

## ■ 何が起きているのか

GitHubの画面でREADMEを編集して保存すると、保存先のブランチにコミットが追加される。手元でも同じブランチから別のコミットを作ると履歴が分岐する。

```text
       R  origin/main：GitHubでREADMEを変更
      /
A---B
      \
       L  main：ローカルでも変更してコミット
```

この状態のpushは `non-fast-forward` や `fetch first` として拒否されることがある。これは「先にリモートの更新を取り込む必要がある」という意味であり、まだ本文の競合が起きたとは限らない。取り込み時に同じ行や近い箇所の変更をGitが自動統合できない場合に、`CONFLICT` が発生する。

## ■ 状況別の選び方

| 状況 | 使う方法 |
| --- | --- |
| 手元に独自のコミットも未コミット変更もない | `git pull --ff-only origin main` |
| 手元に未pushのコミットがある | rebaseで取り込む（手順A） |
| 既に他の人と共有している履歴を保ちたい | mergeで取り込む（手順B） |
| 手元の変更をまだコミットしていない | 先にコミットするかstashで退避する（手順C） |

以下はリモート名が `origin`、GitHubで編集したブランチと現在のブランチが `main` の例である。masterや別ブランチなら名前を読み替える。作業ブランチへmainの変更を取り込む場合は、その作業ブランチにいる状態で実行し、最後のpush先も作業ブランチにする。

## ■ 最初に状態を見る

```bash
git status
git branch --show-current
git fetch origin
git log --oneline --graph --decorate --all -12
```

すでにrebaseやmergeの途中なら、新しいpullを重ねず、進行中の処理を続行するか中止する。未コミット変更がある場合は、先に手順Cを行う。エディタ上の未保存ファイルも保存しておく。

## ■ 手順A：未pushのコミットをrebaseする

### 1. 取り込む

作業ツリーがきれいなmainで実行する。

```bash
git fetch origin
git rebase origin/main
```

競合せず完了したら「4. 確認してpushする」へ進む。競合した場合は処理が途中で止まるので、次の手順を行う。

### 2. READMEの競合箇所を編集する

```bash
git status
git diff --name-only --diff-filter=U
```

README.mdに次のような印が付いている場合がある。

```text
<<<<<<< HEAD
起動方法：python -m app
=======
起動方法：python app.py
>>>>>>> abc1234 (ローカルで起動手順を変更)
```

このrebase例では、上側はリモートの更新を含む積み直し先、下側は現在適用中のローカルコミットの変更である。実際の表示やマーカーの形式は設定によって異なる。

正しい起動方法を確認し、必要な説明を残して編集する。たとえば正しい構成が `python -m app` なら、完成形は次のようにできる。

```text
起動方法：プロジェクトのルートで python -m app を実行する。
```

`<<<<<<<`・`=======`・`>>>>>>>` は削除する。両方の文章を組み合わせる場合もあれば、片方を採用する場合もある。印だけを消して矛盾した説明を残さないようにする。

VSCodeなどの「Current／Incoming」「ours／theirs」は、rebase時には通常のmergeと対応の捉え方が異なる。名前だけで「自分の変更」と判断せず、内容を読んで選ぶ。

### 3. 解決済みとして登録し、続行する

```bash
git add README.md
git diff --cached
git diff --cached --check
git rebase --continue
```

他にも競合ファイルがあれば、それぞれ修正してaddする。`git add` はこの場面では「競合を解決した」とGitに伝える操作でもある。

コミットメッセージのエディタが開いたら、内容を確認して保存・終了する。別のコミットで再び止まった場合も、修正 → add → continueを繰り返す。rebase中は通常の `git commit` で代用せず、`--continue` を使う。

### 4. 確認してpushする

```bash
git status
git log --oneline --graph --decorate -8
git push origin main
```

rebaseが完了したこと、READMEの表示とコマンドの説明が正しいことを確認する。未pushのコミットを積み直しただけなら、通常のpushでよい。確認中にリモートがさらに更新されて拒否された場合は、改めてfetchして差分を確認する。

### 5. 途中で取りやめる場合

```bash
git rebase --abort
```

進行中のrebaseを中止し、開始前に戻す。完了後のrebaseを取り消すコマンドではない。

`git rebase --skip` は「エラーを無視して続ける」操作ではなく、現在適用中のコミットを飛ばす操作である。そのコミットの変更が不要、または既に取り込まれていると確認できた場合だけ使う。

## ■ 手順B：mergeで両方の履歴を残す

rebaseを始めている場合は、先に `git rebase --abort` で中止する。作業ツリーがきれいな状態から実行する。

```bash
git fetch origin
git merge origin/main
```

競合がなければそのまま統合が完了する。競合した場合はREADMEを編集してから次を実行する。

```bash
git add README.md
git diff --cached
git diff --cached --check
git merge --continue
```

エディタが開いたらマージコミットのメッセージを保存・終了する。完了後は `git status` と本文を確認し、`git push origin main` で反映する。

途中でやめる場合は `git merge --abort` を使う。今回のように履歴が分岐していれば、mergeは両方の履歴を親に持つマージコミットを作る。片方が単に先に進んでいるだけなら、通常はfast-forwardになる。

参考：[Git公式：merge](https://git-scm.com/docs/git-merge)。

## ■ 手順C：まだコミットしていない変更がある

変更を残したい場合は、内容を確認してコミットしてから手順AまたはBへ進む。まだコミットにしたくない作業は、stashに一時退避する方法もある。

```bash
git stash push -u -m "README同期前の作業"
git status
git pull --ff-only origin main
```

この例は手元に独自のコミットがない場合である。独自のコミットもあれば、退避後に手順AまたはBで取り込む。`-u` は未追跡ファイルも対象にするが、ignoreされているファイルは含まない。

取り込みが完了してから、退避した変更を戻す。

```bash
git stash list
git stash apply 'stash@{0}'
```

ここでは、直前に作成したstashが `stash@{0}` であることを確認する。`apply` は退避データを残したまま復元するため、内容を確認してから整理できる。

復元時にもREADMEが競合する場合がある。その場合は編集して `git add README.md` を行い、通常のコミットで確定する。stashの復元には `rebase --continue` は使わない。

```bash
git diff --cached
git commit -m "docs: READMEのローカル変更を反映"
git push origin main
```

競合せず復元できた場合も、必要なファイルをaddしてからコミットする。すべての退避対象が正しく戻り、必要な変更を保存できたことを確認してから、該当stashを削除する。

```bash
git stash list
git stash drop 'stash@{0}'
```

別のstashを追加していた場合は番号が変わるので、削除対象を確認する。

参考：[Git公式：stash](https://git-scm.com/docs/git-stash)。

## ■ 強制pushが必要になるケースとの区別

このREADME同期のために、最初から `git push --force` を使わない。取り込んでいないGitHub側の履歴を失わせる可能性がある。

既にpushした「自分専用の作業ブランチ」を意図してrebaseした場合は、更新に `--force-with-lease` が必要になることがある。他の人がその履歴を使っていないか、チームの方針に合うかを確認する。

```bash
# 自分専用の作業ブランチの履歴を意図して更新する場合に限る例
git push --force-with-lease origin fix/readme
```

`--force-with-lease` は、リモートが期待した状態のままかを確認する仕組みである。内容の正しさまで保証しない。未共有のコミットならrebase、既に共有した履歴を保つならmergeを選び、通常のpushで取り込む。保護されたmainへ直接pushできない場合は、作業ブランチをpushしてPRで反映する。

参考：[Git公式：push](https://git-scm.com/docs/git-push)。

---

# ✅ 最重要まとめ（超短縮）

- **main：安定版。直接コミットしない**
- **fix/*：作業場所**
- **GitLab：MR → Merge commit（--no-ff）で main に取り込み**
- **マージ後：main を pull して最新化**
- **終わったブランチ：削除して整理**


---

[Gitの目次](Git-Index) | [Gitの実践](Git-Index#実践)
