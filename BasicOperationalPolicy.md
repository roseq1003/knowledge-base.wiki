# Git ブランチ運用方針

## 1. 基本方針

このリポジトリでは、以下の役割でブランチを運用する。

- `dev`
  - 通常開発用ブランチ
  - 日々の機能追加・修正・README更新などは基本的にここで行う
  - 開発中のコミットは `dev` に積み上げる

- `main`
  - リリース済み・安定版用ブランチ
  - 通常開発では直接更新しない
  - リリース時に `dev` の内容を取り込む
  - 必要に応じて本番向けの緊急修正を行う

---

## 2. 普段の開発フロー

まず `dev` に移動する。

```bash
git switch dev
```

変更後、状態を確認する。

```bash
git status
```

変更したファイルをステージングする。

```bash
git add <ファイル名>
```

例:

```bash
git add README.md
```

コミットする。

```bash
git commit -m "docs: README更新"
```

リモートの `dev` に push する。

```bash
git push origin dev
```

### コマンドの意味

#### `git switch dev`

現在の作業ブランチを `dev` に切り替える。

#### `git status`

現在のブランチ、変更済みファイル、ステージング済みファイルなどを確認する。

#### `git add <ファイル名>`

変更したファイルをステージングエリアに追加する。

`git add` は「コミット対象として選ぶ」操作であり、リモートへの送信ではない。

#### `git commit -m "..."`

ステージング済みの変更をローカルGitの履歴として保存する。

#### `git push origin dev`

ローカルの `dev` のコミットを、リモートリポジトリの `dev` に送る。

---

## 3. リリース時の流れ

リリース時は `main` に移動する。

```bash
git switch main
```

念のため、リモート `main` に自分の知らない更新がないか確認する。

```bash
git fetch origin
```

必要に応じて差分を確認する。

```bash
git log main..origin/main
```

```bash
git diff main..origin/main
```

問題がなければ、`dev` を `main` にマージする。

```bash
git merge --no-ff dev
```

その後、リモート `main` に push する。

```bash
git push origin main
```

### `git merge --no-ff dev` の意味

`dev` の内容を `main` に取り込む。

`--no-ff` を付けることで、fast-forward 可能な場合でも必ずマージコミットを作る。

これにより、

> この時点で `dev` の内容を `main` に取り込んだ

という記録を履歴に残せる。

イメージ:

```text
A---B-------M  main
     \     /
      C---D    dev
```

`M` がマージコミット。

この運用では `main` がリリース時だけ更新されるため、`--no-ff` を使ってリリース単位のまとまりを履歴に残す。

---

## 4. `fetch` と `pull` の違い

### `git fetch origin`

リモートの最新情報をローカルに取得する。

ただし、現在の作業ブランチや作業ファイルには反映しない。

例えば:

```text
A---B---C  origin/main
     ^
     main
```

この状態では、ローカル `main` はまだ `B` のままで、`origin/main` だけが `C` まで進んでいる。

確認用として安全に使える。

```bash
git fetch origin
```

取得後に差分を見る場合:

```bash
git log main..origin/main
```

```bash
git diff main..origin/main
```

### `git pull`

基本的には以下をまとめて行う。

```text
git fetch
+
git merge
```

つまり、リモートの最新情報を取得したあと、そのまま現在のブランチへ取り込む。

便利だが、意図せず統合まで進むことがあるため、変更内容を確認してから取り込みたい場合は `fetch` を使う。

---

## 5. `merge` と `rebase` の使い分け

### `merge`

枝分かれした履歴を合流させる。

```bash
git merge dev
```

既存のコミットをそのまま残しながら統合する。

このリポジトリでは主に、

> `dev` の完成した内容を `main` にリリースする

場面で使う。

リリース時は以下を基本とする。

```bash
git merge --no-ff dev
```

---

### `rebase`

現在のブランチ側のコミットを、指定した基点の後ろへ積み直す。

例:

```bash
git fetch origin
git rebase origin/main
```

イメージ:

```text
前:

A---B---R       origin/main
     \
      L1---L2   作業ブランチ

後:

A---B---R---L1'---L2'
```

`L1'`、`L2'` は作り直されたコミットなので、元の `L1`、`L2` とはコミットIDが異なる。

### この運用での考え方

`rebase` は、

- 未pushの個人作業
- 作業ブランチを最新の `main` に追従させたい時
- 履歴を直線的に整理したい時

に使う。

一方、`dev` から `main` へリリースする操作としては、基本的に `merge --no-ff` を使う。

---

## 6. `reset` とは

`reset` は、ブランチが指しているコミット位置を動かす操作。

例:

```text
A---B---C---D
            ^
           main
```

ここで、

```bash
git reset --hard B
```

とすると、

```text
A---B
    ^
   main
```

のように `main` の位置を戻せる。

### `git reset --hard dev`

`main` にいる状態で、

```bash
git reset --hard dev
```

を実行すると、`main` を `dev` と同じコミット位置に強制的に合わせられる。

ただし `--hard` は作業ファイルやステージング中の変更も消すため、通常運用では多用しない。

履歴修復や「このブランチを別ブランチと完全一致させたい」という特殊な場面で使う。

---

## 7. 緊急バグ修正について

通常のバグ修正は `dev` で行い、次回リリース時に `main` へ反映する。

本番環境ですぐに修正が必要な場合は、`main` から修正ブランチを切る方法もある。

例:

```bash
git switch main
git switch -c hotfix/fix-example
```

修正後:

```bash
git add .
git commit -m "fix: 緊急修正"
```

その後 `main` に取り込み、さらに必要なら `dev` にも同じ修正を戻す。

---

## 8. リモート `dev` が `main` より 1 commit behind と表示される場合

`main` へ `dev` を `--no-ff` でマージすると、`main` にだけマージコミットが1つ増える。

例:

```text
A---B---C       dev
         \
          M     main
```

この場合、GitHub上で `dev` に

```text
This branch is 1 commit behind main
```

と表示されることがある。

これは `dev` のコード内容が古いとは限らず、

> `main` にだけマージコミット `M` が存在する

という意味の場合がある。

今回の運用では正常な状態として扱う。

---

## 9. 基本ルールまとめ

### 普段の開発

```bash
git switch dev
git status
git add <ファイル名>
git commit -m "..."
git push origin dev
```

### リリース

```bash
git switch main
git fetch origin
git merge --no-ff dev
git push origin main
```

### 考え方

```text
dev
= 日常開発用

main
= リリース済み・安定版

merge --no-ff
= devをmainへ取り込み、リリース単位の記録を残す

fetch
= リモートの最新情報だけ取得する

pull
= fetch + 取り込み

rebase
= 自分側のコミットを別の基点へ積み直す

reset
= ブランチの指す位置を動かす
```

---

## 10. このリポジトリでの推奨運用

今後は以下を基本とする。

```text
1. 普段は dev で作業する
2. dev に commit / push する
3. リリース時だけ main に切り替える
4. main で `git merge --no-ff dev`
5. `git push origin main`
6. main への直接コミットは原則行わない
7. 緊急修正時のみ main 起点の hotfix を検討する
```

これにより、`main` の履歴を「リリース・安定版の履歴」として追いやすくする。
