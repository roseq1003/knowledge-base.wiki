[Home](Home) › [開発・運用の手順](Practice-Workflow)

> 運用例：GitLab・個人開発向け。変更ごとに作業ブランチを作り、MRで取り込む方式である。


# Git 運用ルール（GitLab・個人開発向け）

このドキュメントは、GitLab を利用した **個人開発向けの最も安全でシンプルな Git 運用フロー**をまとめたものです。
川野さんのプロジェクトの実運用に合わせた形で作成しています。

---

# 1. 基本方針

- **main には直接コミットしない（禁止）**
- 修正はすべて **fix/xxx ブランチ**で行う
- GitLab の **Merge Request（MR）** で main に取り込む
- マージ方法は **Merge commit（--no-ff）** を使用
- main は常に最新の「正史（安定版）」として維持

この運用により、履歴の破壊や衝突の肥大化などのトラブルを最小化できる。

---

# 2. 基本的な作業フロー（完成形）

## ① main を最新化する
```bash
git switch main
git pull origin main
```
main には触らないが、常に最新状態へ同期しておく。

---

## ② main から修正ブランチを作成して作業
```bash
git switch -c fix/<修正名>
```
修正が完了したら：
```bash
git add -A
git commit -m "fix: バグ修正の内容"
git push -u origin fix/<修正名>
```
プッシュすると GitLab が Merge Request を作る提案を出す。

---

## ③ GitLab で Merge Request 作成 → merge commit でマージ
- MR（Merge Request）を作成し、そのまま `Merge commit` を選択してマージする。
- これにより **origin/main が新しい安定版（正史）** となる。

> 注意: GitLab の設定で「Fast-forward only」が有効だとマージできないため、main は Merge commit が許可されている必要がある。

---

## ④ ローカル main を最新に取り込む
```bash
git switch main
git pull origin main
```
これにより、ローカルの main も GitLab の状態と一致する。

---

## ⑤ 修正ブランチを削除（後片付け）
```bash
git branch -d fix/<修正名>
git push origin --delete fix/<修正名>
```
不要なブランチは整理しておくと運用がスッキリする。

---

# 3. ブランチ命名規則（推奨）

目的ごとに prefix を分けると整理しやすい：

```
fix/local-operation
fix/http-timeout
feature/add-dashboard
chore/cleanup-scripts
```

---

# 4. よくあるトラブルと回避策

### ✔ main に誤ってコミットしてしまった
→ コミットを修正ブランチへ移動させ、main を origin/main に戻す。

### ✔ コンフリクトが大きくなる
→ MR ごとに小まめに main に取り込むことで被害を最小化。

### ✔ main の履歴がぐちゃぐちゃになる
→ merge commit（--no-ff）を使うことで「修正のまとまり」を明確にできる。

---

# 5. GitLab 側の推奨設定（任意）

- **Protected Branch** で main を保護（直接 push 禁止）
- **Merge commit を有効化**（Fast-forward only はオフ）
- MR テンプレートを用意すると運用がさらに安定

---

# 6. まとめ（最重要ポイント）

- main は安定版。**触らない**
- 修正は fix ブランチ
- GitLab で MR → merge commit
- マージ後にローカル main を pull
- ブランチ削除で整理

このサイクルだけ回しておけば、年間を通して Git トラブルはほぼ発生しない。

---

川野さんの GitHub Wiki / GitLab Wiki にそのまま貼り付けて使えるように最適化済みです。

必要なら、この内容を **GitLab Wiki 用の階層構造**（Home → Git基本 → 運用ルール → MRフロー 等）に分割した版も作れます。


---

[知識・基礎](Knowledge) | [実践ガイド・早見表](Practice)
