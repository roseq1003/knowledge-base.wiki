# Git 運用ルールまとめ

---

# 1. GitFlow（安定型）

```
main … もっとも安定
develop … 開発用
feature/* … 機能ブランチ
hotfix/* … 緊急修正
```

### ルール
- main に直接 push しない
- feature → develop → main の順でマージ

---

# 2. Trunk-Based（軽量・高速）

```
main のみが中心
feature/<短期間のブランチ> をこまめに merge
```

### ルール
- ブランチは短寿命（1日〜数日）
- 小さなコミット＆小さい PR

---

# 3. コミットメッセージ規約（例）

```
feat: 新機能追加
fix: バグ修正
docs: ドキュメント変更
refactor: 仕様変更なしのコード整理
style: フォーマット修正
```

---

# 4. PR（Pull Request）の流れ
1. feature で作業  
2. push  
3. PR を作る（テンプレを使う）  
4. レビュー  
5. main or develop へ merge  
