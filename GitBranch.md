[Home](Home) › [知識・基礎](Knowledge)

```
🌿 ブランチとは？

一言で言うと：

履歴の「分岐した世界線」

🧠 イメージ

最初はこう：

A --- B --- C   (main)


ここで新機能を作りたくなったら：

A --- B --- C   (main)
            \
             D --- E   (feature)


👉 これがブランチ。

main に影響を与えずに作業できる。

🔹 なぜ必要？

本番コードを壊したくない

複数人で同時開発したい

実験したい

🔹 実際のコマンド
git branch feature


ブランチ作成

git switch feature


移動

または一発で：

git switch -c feature

🌍 じゃあ remote との関係は？

ここが本題。

🧠 ローカルブランチ vs リモートブランチ

あなたのPCには：

main
feature


がある。

GitHubにも：

origin/main
origin/feature


がある。

🔥 重要ポイント

ローカルとリモートのブランチは別物。

ローカル
main

リモート
origin/main


この origin/main は：

「GitHub側のmainの状態をローカルにコピーしたもの」

📦 push するとどうなる？
git push origin main


意味：

ローカルの main を
origin（GitHub）の main に送る

📥 pull すると？
git pull origin main


意味：

GitHubの main を
ローカルの main に取り込む

🧠 図で理解
ローカルmain  ←→  origin/main（GitHub）

🎯 ブランチ × remote の関係まとめ
概念	何？
branch	履歴の分岐
local branch	自分のPCの世界線
remote branch	GitHub上の世界線
origin	リモートの名前
🔥 実務でよくある流れ

main から分岐

git switch -c feature-login


作業 & commit

GitHubへ送る

git push -u origin feature-login


GitHubでPull Request作成

main にマージ

🚀 もっと核心いく？

実はブランチって：

👉 ただの「コミットへのポインタ（目印）」なんだ。

ブランチ = ラベルみたいなもの。

ここ理解すると「Gitの正体」が見える。
```

---

[知識・基礎](Knowledge) | [実践ガイド・早見表](Practice) | [開発・運用の手順](Practice-Workflow)
