[Home](Home) › [Python](Python-Index)

> 対象：Windows・VSCode・Python。既存のパッケージ作成スクリプトとVSCodeタスクを使う手順である。

## 前提として、VSCodeでタスク構成の設定とパッケージ作成スクリプト(.py)のDLが必要。たぶん下のURLみればすぐできる。<br>
https://github.com/roseq1003/knowledge-base/tree/main/create_package

---
## (1) フォルダ構成構築
- 適当にそのPJを格納するフォルダをつくる。<br>
フォルダは下記ように専用のフォルダを用意したほうがいいと思う。今後の説明ではこのパスを用いる。<br>
パス： C:\Users\●●\Desktop\Python_env\Project\Ext_spetification<br>

- 作成したフォルダーにDLしたcreate_package.pyを置く。<br>

- VSCode上で、下記の手順でPJフォルダ構成を作成する。<br>
```
※ VSCode上では上記で作成したフォルダーを開いておいてね！
⓵ Ctrl + Shift + P でコマンドパレットをひらく
⓶ Tasks: Run Task を実行
⓷ "Create Python Package"を選択
⓸ パッケージ名を入力。ex. my_pkg
⓹ 任意で依存パッケージを入力。あとpip installできるのでここではなくてもok
⓺ パッケージが構成されるため、フォルダーを確認する
⓻ create_package.pyは削除
```
---
## (2) 仮想環境構築
- VSCodeのターミナルで、カレントディレクトリを作成したフォルダにする。<br>
```
cd C:\Users\●●\Desktop\Python_env\Project\Ext_spetification\"作成時のパッケージ名"
```

- VSCodeのターミナルで、venv実行(仮想環境作成)する。<br>
```
python -m venv venv
- 二個目のvenvが仮想環境名。<br>
※ 上のやり方でパッケージ作成したらあらかじめvenv作成されてるので、その場合は削除しといてok
```

- 作成したらVSCodeから"新しい環境が作成されました。これをワークスペース フォルダーに選択しますか?"が表示されるため"はい"を押す。<br>
- このポップアップが出ない場合、venv/Scriptまでいって./activateで仮想環境適用
⇒ これで仮想環境の構築完了！！
---

---

[Pythonの目次](Python-Index) | [Pythonの実践](Python-Index#実践)
