[Home](Home) › [開発・運用の手順](Practice-Workflow)

> 運用例：固定の `fix/all` を開発用、`main` を配布用に使う方式です。適用するプロジェクトを決めて利用してください。

# Git運用ルール

## 基本方針

本プロジェクトでは以下の2ブランチで運用する。

```text
main
└─ リリース用（安定版）

fix/all
└─ 開発用
```

通常の開発作業は全て `fix/all` ブランチで実施する。

`main` ブランチは実際に運用・配布するバージョンのみを管理する。

---

# 開発フロー

## 1. 開発開始

作業前に必ず開発ブランチへ移動する。

```bash
git checkout fix/all
```

確認

```bash
git branch
```

例

```text
* fix/all
  main
```

---

## 2. コード修正

通常通り開発を実施する。

---

## 3. コミット

変更内容をコミットする。

```bash
git add .
git commit -m "fix: CSV監視不具合修正"
```

例

```bash
git commit -m "feat: Teams通知追加"
git commit -m "fix: CSV読込不具合修正"
git commit -m "refactor: logger整理"
git commit -m "docs: README更新"
```

---

## 4. GitLabへ反映

```bash
git push
```

---

# リリースフロー

## 1. fix/allの内容確認

```bash
git checkout fix/all
git status
```

以下の状態であることを確認する。

```text
nothing to commit, working tree clean
```

---

## 2. mainへ反映

```bash
git checkout main
git merge fix/all
```

---

## 3. GitLabへ反映

```bash
git push origin main
```

---

## 4. タグ付与

リリース版としてタグを付与する。

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

# タグの考え方

タグは「その時点の完成版」を示す。

例

```text
v1.0.0
監視機能完成版

v1.1.0
Teams通知改修版

v1.2.0
レポート機能追加版

v2.0.0
大規模改修版
```

タグを付けることで後からその時点のソースへ戻ることができる。

例

```bash
git checkout v1.0.0
```

---

# よく使うコマンド

## 現在のブランチ確認

```bash
git branch
```

---

## 変更確認

```bash
git status
```

---

## 履歴確認

```bash
git log --oneline
```

---

## タグ確認

```bash
git tag
```

---

## GitLabへ反映

```bash
git push
```

---

# 運用イメージ

```text
fix/all
│
├─ 日常開発
├─ 修正
├─ 機能追加
└─ テスト
        ↓

main
│
└─ リリース版
        ↓

tag
│
├─ v1.0.0
├─ v1.1.0
└─ v2.0.0
```

つまり

fix/all = 工事現場

main = 出荷品

tag = 出荷した製品番号

として扱う。

---

[知識・基礎](Knowledge) | [実践ガイド・早見表](Practice)
