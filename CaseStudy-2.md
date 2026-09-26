[Home](Home) › [トラブル対処](Practice-Troubleshooting)

git を間違った場所に作ってしまったときの対処方法
1. まず状況確認（安全チェック）
Shell# ① Git リポジトリのルートを確認git rev-parse --show-toplevel# ② .git が存在するか確認ls -a# ③ リモート設定の確認git remote -vその他の行を表示する

2. パターンA：間違った場所で git init してしまった（ここを Git 管理したくない）
対処方法
.git ディレクトリを削除するだけで OK。
※ ファイル本体は消えません。Git の管理情報だけが消えます。
Shellrm -rf .gitその他の行を表示する

3. パターンB：親フォルダで git init してしまい、サブフォルダだけを管理したい
方法1：履歴不要（簡単）

親フォルダの .git を削除
Shellrm -rf .gitその他の行を表示する

管理したいサブフォルダで再 git init
Shellcd subfoldergit initgit add .git commit -m "Initial commit"その他の行を表示する


方法2：履歴を保ったままサブフォルダに切り出したい（上級）
git filter-repo（推奨）
Shellgit filter-repo --subdirectory-filter subfolderその他の行を表示する
git subtree split
Shellgit subtree split --prefix=subfolder -b subfolder-onlygit switch --create clean-main subfolder-onlyその他の行を表示する

4. パターンC：サブフォルダで git init してしまい、本当は親フォルダをルートにしたい
方法1：履歴不要（簡単）
Shellcd subfoldermv .git ../.git.backup_apprm -rf ../.git.backup_appcd ..git initgit add .git commit -m "Initial commit at project root"その他の行を表示する
方法2：履歴を保ったまま .git を親に移す（中級）


.git を親に移動
Shellcd subfoldermv .git ..その他の行を表示する


.git/config を編集
[core]
    worktree = /parent/path



状態確認
Shellgit statusgit rev-parse --show-toplevelその他の行を表示する


方法3：ベアリポ＋ work-tree を使う（安全・堅牢）
Shell# 親にベアリポ作成cd parentgit init --bare .repo.git# サブフォルダの履歴を pushcd subfoldergit remote add origin /parent/.repo.gitgit push -u origin HEAD:main# 親を作業ツリーとして checkoutcd parentgit --git-dir=/parent/.repo.git --work-tree=/parent checkout -f main# .git を作成して gitdir を指定echo "gitdir: /parent/.repo.git" > /parent/.gitその他の行を表示する

5. パターンD：クローン先の場所を間違えた（フォルダごと移動したい）
対処
フォルダを移動するだけで OK。
Git はパスに依存しません。

6. パターンE：入れ子（ネスト）になってしまった
入れ子をやめたい
Shellrm -rf child/.gitその他の行を表示する
サブモジュールとして扱いたい
Shellgit submodule add <child_repo_url> path/to/childgit commit -m "Add child as submodule"その他の行を表示する

7. パターンF：リモート URL を間違えた
Shellgit remote -vgit remote set-url origin <NEW_URL>git ls-remote originその他の行を表示する

8. よくある落とし穴チェックリスト

git status が膨大 → 管理ルートが上すぎる
not a git repository → .git の場所が違う
組織端末で安全性チェックに引っかかる
Shellgit config --global --add safe.directory /repo/pathその他の行を表示する



9. 迷ったときの最も安全な対処

.git のバックアップを取る
最終的なリポジトリのルートを決める
履歴の要否で判断

履歴不要 → .git を削除して作り直し
履歴必要 → filter-repo / subtree / ベアリポを検討

---

[知識・基礎](Knowledge) | [実践ガイド・早見表](Practice)
