[Home](Home) › [Git](Git-Index)

# Git運用ルール：dev・fix・main

## 基本方針

PoC・開発段階の作業は `dev`、正式リリース後の修正は `fix` で行う。`main` はリリースする内容が確定した時点でのみ更新する。

| ブランチ | 役割 | mainへ取り込むタイミング |
| --- | --- | --- |
| `dev` | PoC・開発中の機能を実装・検証する | 検証を終え、正式にリリースするとき |
| `fix` | 正式リリース済みの版を修正する | 修正を検証し、修正版をリリースするとき |
| `main` | 正式に運用・配布するリリース版を管理する | リリース時のみ更新する |

- 日常の実装・修正を `main` 上で直接行わない。
- 修正用ブランチの名前は `fix` とし、旧称の `fix/all` は使用しない。
- リリース前の不具合修正は `dev` で行う。正式リリース後の修正は `fix` で行う。
- 正式リリース後も、次期版の開発やPoCは `dev` で行う。未リリースの機能を修正版へ混ぜないため、`fix` はリリース済みの `main` を起点とする。
- ブランチをリモートへpushするだけではリリースとはしない。検証済みの内容を `main` に取り込み、タグを付けたものをリリース版とする。

## 運用の流れ

```text
PoC・開発段階
  devで実装・検証
       ↓ 正式リリース時
  mainへ取り込み → タグ v1.0.0

正式リリース後の修正
  mainを起点にfixで修正・検証
       ↓ 修正版のリリース時
  mainへ取り込み → タグ v1.0.1
       ↓
  devにもmainの修正を取り込む
```

## 1. devでPoC・開発を進める

### devを初めて作る場合

`main` とリモート `origin` が存在する前提である。ブランチを切り替える前に、未コミットの変更をコミットまたは退避しておく。

```bash
git switch main
git pull --ff-only origin main
git switch -c dev
git push -u origin dev
```

### 既存のdevで作業する場合

```bash
git switch dev
git pull --ff-only origin dev
git status
```

コードを編集・検証し、差分を確認してコミットする。

```bash
git diff
git add .
git commit -m "feat: 通知機能を追加"
git push origin dev
```

この段階では `main` を更新しない。コミットメッセージの例は以下のとおりである。

```text
feat: 機能を追加
fix: 不具合を修正
refactor: 実装を整理
docs: ドキュメントを更新
```

メッセージの `fix:` は変更の種類であり、ブランチ名とは別である。`dev` 上の不具合修正にも使用できる。

## 2. devから正式リリースする

リリースする機能を検証し、必要な変更をコミット・pushしてから実施する。

```bash
git switch dev
git pull --ff-only origin dev
git status
```

未コミットの変更がなく、リリース対象が確定していることを確認する。その後、`main` へ取り込む。

```bash
git switch main
git pull --ff-only origin main
git merge --no-ff dev
```

取り込み後の状態でも必要なテストを行う。競合が起きた場合は解消し、マージと検証を完了してから次へ進む。

```bash
git push origin main
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

タグ名はリリースごとに変える。上記の `v1.0.0` は初回リリースの例である。

## 3. 正式リリース後はfixで修正する

### fixを初めて作る場合

正式リリース済みの `main` から作成する。開発途中の `dev` からは作成しない。

```bash
git switch main
git pull --ff-only origin main
git switch -c fix
git push -u origin fix
```

### 既存のfixで次の修正を始める場合

前回の修正がリリース済みであることを確認し、最新の `main` を取り込んでから作業する。

```bash
git switch main
git pull --ff-only origin main
git switch fix
git pull --ff-only origin fix
git merge main
```

修正と検証を行い、差分を確認してコミットする。

```bash
git diff
git add .
git commit -m "fix: CSV読込の不具合を修正"
git push origin fix
```

検証中の修正は `fix` に置き、リリースするまでは `main` に取り込まない。

## 4. fixから修正版をリリースする

```bash
git switch fix
git pull --ff-only origin fix
git status
```

未コミットの変更がなく、修正内容を検証済みであることを確認する。

```bash
git switch main
git pull --ff-only origin main
git merge --no-ff fix
```

取り込み後も検証し、問題がなければpushとタグ付けを行う。

```bash
git push origin main
git tag -a v1.0.1 -m "Release v1.0.1"
git push origin v1.0.1
```

### 修正をdevにも反映する

次期版で同じ不具合が戻らないよう、リリース済みの修正を `dev` にも取り込む。

```bash
git switch dev
git pull --ff-only origin dev
git merge main
```

競合があれば解消し、テスト後に `git push origin dev` を実行する。この同期では `main` は更新されない。

## GitLabのMRを使う場合

`main` が保護されている場合やレビューを行う場合は、上記のローカルでのマージ・mainへのpushに代えてMRを使う。

| リリース内容 | MRの向き |
| --- | --- |
| PoCを終えた初回版・次期開発版 | `dev` → `main` |
| 正式リリース後の修正版 | `fix` → `main` |

MRはリリース準備が整った時点でマージする。タグはMRをマージした後の `main` に付ける。ローカルでタグを付ける場合は、先に `git switch main` と `git pull --ff-only origin main` で同期する。

## タグと確認コマンド

タグはリリース時点のコミットを指す目印である。既存のリリースタグを付け替えず、新しい版には新しいタグを使う。

| コマンド | 確認する内容 |
| --- | --- |
| `git branch --show-current` | 現在のブランチ |
| `git status` | 未コミットの変更 |
| `git diff` | 編集した差分 |
| `git log --oneline --graph --all` | ブランチを含む履歴 |
| `git tag` | タグの一覧 |
| `git show v1.0.0` | 指定したタグの内容 |

過去の版を確認する場合は `git switch --detach v1.0.0` で切り替えられる。この状態は作業ブランチ上ではないため、確認後は `git switch dev` などで戻る。

## 旧ブランチから移行する場合

旧ブランチに未リリースの開発と保守修正が混在している可能性があるため、名前だけを変更して `fix` として使わない。

- 未リリースの開発は `dev` に引き継ぐ。
- `fix` はリリース済みの `main` から作成し、必要な修正だけを引き継ぐ。
- Gitでは `fix/all` と `fix` を同じリポジトリ内に同時に置けない。ローカルとリモートの両方で、旧ブランチの履歴を `legacy-fix-all` などの別名へ保存し、旧名を整理してから `fix` を作成する。
- 移行対象のコミットを確認し、移行後の動作確認が済むまで別名で保存した旧ブランチは残す。

このページは運用方針と手順の説明である。既存プロジェクトのブランチ移行は、対象の状態を確認して別途行う。

参考：[Git公式：ブランチの切り替え](https://git-scm.com/docs/git-switch)、[マージ](https://git-scm.com/docs/git-merge)、[タグ](https://git-scm.com/docs/git-tag)。

[Gitの目次](Git-Index) | [Gitの実践](Git-Index#実践)
