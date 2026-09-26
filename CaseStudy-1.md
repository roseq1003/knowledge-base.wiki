[Home](Home) › [開発・運用の手順](Practice-Workflow)

## コミット ~ プッシュの方法
### ① まだローカルをGit管理していない場合

まず、VSCodeでそのプロジェクトフォルダを開いてね。

1️⃣ ターミナルを開く

VSCode上部メニュー
表示 → ターミナル

2️⃣ Gitを初期化
git init

3️⃣ リモート（GitHubなど）を登録

Git上にリポジトリを作ったってことなので、そのURLを登録する。

git remote add origin https://github.com/ユーザー名/リポジトリ名.git

※SSHなら：  
git remote add origin git@github.com:ユーザー名/リポジトリ名.git

4️⃣ ファイルをステージング  
git add .

5️⃣ イニシャルコミット  
git commit -m "Initial commit"

6️⃣ pushする  
git branch -M main  
git push -u origin main

これで完了 🎉
  
### ② すでにGit管理済み（.gitフォルダがある）場合

確認：

ls -a


.git があればOK。

その場合は：

git add .
git commit -m "Initial commit"
git push -u origin main

🔥 VSCodeのGUIでやる方法（ターミナル使わない）

左側の「ソース管理」アイコンをクリック

「リポジトリを初期化」ボタンを押す（まだなら）

「＋」で全部ステージ

メッセージに Initial commit と入力

「コミット」

「ブランチを公開」または「同期」
  
### ⚠️ よくあるミス

READMEがGitHub側にあるとpushできないことがある
→ その場合は：

git pull origin main --allow-unrelated-histories  


💡 これからの基本コマンド

### 変更したら：

git add .  
git commit -m "変更内容"  
git push

もう -u origin main は不要。


```
Gitの超ざっくり構造

Gitには大きく3つの状態がある：

① 作業フォルダ（Working Directory）
② ステージ（Index）
③ コミット履歴（Repository）


そして

ローカル → リモート（GitHub）


という流れ。

① git init
git init

🔹 何してる？

.git フォルダを作る

「このフォルダをGit管理下に置く」と宣言している

.git の中に

コミット履歴

ブランチ情報

設定

が保存される。

👉 Gitが使える状態にするスイッチ。

② git remote add origin URL
git remote add origin https://github.com/...

🔹 何してる？

「このローカルリポジトリの送信先はここです」と登録している

用語

remote = リモート先

origin = リモートの名前（慣習）

URL = GitHubの場所

👉 「GitHubとの接続設定」

確認：

git remote -v

③ git add .
git add .

🔹 何してる？

作業フォルダ → ステージに移動。

変更を「次のコミットに含めるよ」と予約している。

. は「全部」。

④ git commit -m "Initial commit"
git commit -m "Initial commit"

🔹 何してる？

ステージ → 履歴に確定保存。

つまり：

「この瞬間のスナップショットを保存」

-m はメッセージ。

⑤ git branch -M main
git branch -M main

🔹 何してる？

今のブランチ名を main に変更している。

昔は master がデフォルトだった。

-M は強制リネーム。

⑥ git push -u origin main
git push -u origin main

🔹 何してる？

ローカルの main を
GitHub（origin）の main に送信。

-u の意味

「今後このブランチは origin/main を追跡する」

だから次からは：

git push


だけでOK。
```


---

[知識・基礎](Knowledge) | [実践ガイド・早見表](Practice)
