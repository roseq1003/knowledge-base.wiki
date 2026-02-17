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
