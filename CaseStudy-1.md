① まだローカルをGit管理していない場合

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