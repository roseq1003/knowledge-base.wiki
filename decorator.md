参考：https://qiita.com/Bashi50/items/0fc15f57cedebf1b0cc7

# Pythonのデコレータとは何か

デコレータは、ざっくり言うと

> **関数を受け取って、その関数に何か機能を追加したり、別の形に変えたりする仕組み**

と考えると分かりやすい。

---

## 1. 基本形

例えば、

```python
@my_decorator
def hello():
    print("こんにちは")
```

というコードがあった場合、これはだいたい次と同じ意味になる。

```python
def hello():
    print("こんにちは")

hello = my_decorator(hello)
```

つまり、

```python
@my_decorator
```

は、

```python
hello = my_decorator(hello)
```

を短く書くための記法と考えられる。

---

## 2. デコレータを付けると何が起きるか

例えば次のようなデコレータがあるとする。

```python
def my_decorator(func):
    def wrapper():
        print("関数の前")
        func()
        print("関数の後")

    return wrapper
```

これを、

```python
@my_decorator
def hello():
    print("こんにちは")
```

と書くと、実質、

```python
def hello():
    print("こんにちは")

hello = my_decorator(hello)
```

となる。

`my_decorator(hello)` は `wrapper` を返しているので、最終的にはイメージとして、

```python
hello = wrapper
```

のような状態になる。

そのため、

```python
hello()
```

を実行すると、元の `hello()` が直接実行されるのではなく、まず `wrapper()` が実行される。

処理の流れは、

```text
hello()
↓
実際には wrapper() が呼ばれる
↓
print("関数の前")
↓
func()
↓
元の hello() が実行される
↓
print("こんにちは")
↓
wrapper() に戻る
↓
print("関数の後")
```

となる。

出力は、

```text
関数の前
こんにちは
関数の後
```

になる。

---

## 3. 「hello() を呼んだだけなのにデコレータが動く」のはなぜか

ポイントは、

> **デコレータを付けた時点で、`hello` という名前が元の関数そのものを指していない場合がある**

ということ。

つまり、

```python
hello()
```

を実行したときに「デコレータが後から勝手に割り込んでくる」というより、

```python
hello = my_decorator(hello)
```

によって、すでに `hello` がデコレータ後の関数に置き換わっている。

この考え方が重要。

---

## 4. デコレータは何のために使うのか

大きな理由の1つは、

> **いろいろな関数に同じ機能を付けたいとき、その共通処理を再利用するため**

というもの。

例えば10個の関数すべてで、

```python
print("開始")
```

と

```python
print("終了")
```

を書きたい場合、毎回関数の中に書くと重複する。

```python
def func_a():
    print("開始")
    # 本処理
    print("終了")

def func_b():
    print("開始")
    # 本処理
    print("終了")
```

そこで、

```python
def logging(func):
    def wrapper():
        print("開始")
        func()
        print("終了")

    return wrapper
```

とすれば、

```python
@logging
def func_a():
    print("Aの処理")

@logging
def func_b():
    print("Bの処理")
```

のように書ける。

つまり、再利用しているのは元の関数ではなく、

> **関数に追加する共通機能**

と考えるとよい。

---

## 5. デコレータが向いている処理

例えば次のようなもの。

- ログ出力
- 認証
- 権限チェック
- 実行時間の計測
- キャッシュ
- エラー処理
- Webフレームワークへのルート登録
- 普通の関数を別の使い方ができる形へ変換する処理

一言で言うと、

> **「この関数たち全部に同じ仕組みを付けたい。でも関数の中には毎回書きたくない」**

というときに便利。

---

# `@contextmanager` の場合

今回のコードには、

```python
@contextmanager
def database():
    ...
```

がある。

これは、

```python
def database():
    ...

database = contextmanager(database)
```

と考えられる。

`contextmanager` は、ジェネレータ関数を

```python
with database() as db:
```

という形で使えるコンテキストマネージャへ変換してくれる。

つまり、

```python
@contextmanager
```

の役割は、

> **普通の `yield` を使った関数を、`with` で使える形へ変換する**

こと。

---

# `@app.get("/")` の場合

FastAPIでは、

```python
@app.get("/")
def home():
    ...
```

という形が出てくる。

これは少し形が違う。

```python
@app.get("/")
```

の部分では、まず

```python
app.get("/")
```

が実行される。

`app.get("/")` は、デコレータとして使える関数を返す。

そのため、イメージとしては、

```python
decorator = app.get("/")

def home():
    ...

home = decorator(home)
```

となる。

もっと短く書くと、

```python
home = app.get("/")(home)
```

という形。

---

## 6. `@app.get("/")` は何をしているか

主な役割は、

> **「この `home` 関数を、GET `/` の処理としてFastAPIに登録する」**

こと。

つまり、

```python
@app.get("/")
def home():
    ...
```

を見たら、

> 「`home` を `/` のGET担当として登録している」

と考えればよい。

---

## 7. `home()` を呼ぶたびに `@app.get("/")` が動くのか

基本的には違う。

```python
@app.get("/")
def home():
    ...
```

が読み込まれた時点で、ルート登録の処理が行われる。

その後、

```python
home()
```

を直接呼ぶたびに `app.get("/")` 自体が毎回実行される、という意味ではない。

ただし、デコレータによっては、元の関数を `wrapper` に置き換えるものもある。

その場合は、関数を呼ぶたびにデコレータが追加した処理が実行される。

---

# デコレータを見たときに確認するポイント

`@何か` を見たら、まず、

> **「このデコレータは、この関数に何をしている？」**

と考える。

特に次の3点を見ると分かりやすい。

---

## 1. 登録系か、ラップ系か、変換系か

### 登録系

```python
@app.get("/")
```

のようなもの。

主に、

> この関数を何かの処理として登録する

ために使う。

---

### ラップ系

```python
@logging
@login_required
```

のようなもの。

関数の前後に処理を追加することが多い。

---

### 変換系

```python
@contextmanager
```

のようなもの。

元の関数を、別の使い方ができる形に変換する。

---

## 2. 関数を呼ぶたびに追加処理が走るか

ラップ系では、

```python
func()
```

を呼ぶたびにログ出力や認証処理などが実行されることがある。

登録系では、定義時に登録処理をするだけの場合もある。

---

## 3. 引数や戻り値が変わっていないか

デコレータによっては、元の関数の引数や戻り値を加工することもある。

自作デコレータや慣れていないデコレータなら、その中身を見ると理解しやすい。

---

# 今回のコードでの分類

今回出てくる、

```python
@app.get("/")
```

は、

> **登録系**

と考えればよい。

そして、

```python
@contextmanager
```

は、

> **変換系**

と考えればよい。

---

# まとめ

デコレータは、

> **関数を受け取って、その関数に機能を追加したり、登録したり、別の形へ変換したりする仕組み**

と考えると分かりやすい。

基本形は、

```python
@decorator
def func():
    ...
```

で、これは、

```python
def func():
    ...

func = decorator(func)
```

とほぼ同じ。

引数付きの場合、

```python
@decorator("abc")
def func():
    ...
```

は、

```python
def func():
    ...

func = decorator("abc")(func)
```

と考えられる。

そしてデコレータを使う大きな理由は、

> **いろいろな関数に共通の機能を付けたいとき、その処理を毎回書かずに再利用できるから**

ということ。
