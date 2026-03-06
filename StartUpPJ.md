## 前提として、VSCodeでタスク構成の設定とパッケージ作成スクリプト(.py)下からDLできる。たぶんすぐできる。<br>
https://github.com/roseq1003/knowledge-base/tree/main/create_package
---
## (1) 仮想環境構築
- 適当にそのPJを格納するフォルダをつくる。<br>
フォルダは下記ように専用のフォルダを用意したほうがいいと思う。今後の説明ではこのパスを用いる。<br>
パス： C:\Users\●●\Desktop\Python_env\Project\Ext_spetification<br>

- VSCodeを立ち上げ、作成したフォルダーを開き、DLしたcreate_package.pyを置く。<br>

- VSCode上で、作成したフォルダー内にPJフォルダ構成を作成する。<br>
```
⓵ Ctrl + Shift + P でコマンドパレット
⓶ Tasks: Run Task を実行
⓷ "Create Python Package"を選択
⓸ パッケージ名を入力。ex. my_pkg
⓹ 任意で依存パッケージを入力。あとpip installできるのでここではなくてもok。
⓺ パッケージが構成されるため、フォルダーを確認する。
⓻ create_package.pyは削除
```

- VSCodeのターミナルで、カレントディレクトリを作成したフォルダにする。<br>
```
cd C:\Users\●●\Desktop\Python_env\Project\Ext_spetification
```

- VSCodeのターミナルで、venv実行(仮想環境作成)
```
python -m venv 
```




---
## (2) PJフォルダ構成を構築


---