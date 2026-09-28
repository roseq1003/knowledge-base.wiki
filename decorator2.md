# デコレータ適用後の `hello` と `hello()` の違い

デコレータを理解するときに一番重要なのが、

```python
hello
```

と

```python
hello()
```

の違い。

---

## 1. `hello` は関数そのもの

例えば、

```python
def hello():
    print("こんにちは")
```

と書いた場合、

```python
hello
```

は、

> **hello 関数そのもの**

を指している。

つまり、まだ実行はしていない。

---

## 2. `hello()` は関数を実行する

一方、

```python
hello()
```

と `()` を付けると、

> **hello 関数を実行する**

という意味になる。

この場合、

```text
こんにちは
```

と表示される。

---

## 3. 関数そのものは変数に入れられる

Pythonでは、関数も値として扱える。

例えば、

```python
def hello():
    print("こんにちは")

x = hello
```

とすると、

```python
x
```

には `hello` 関数そのものが入る。

なので、

```python
x()
```

と書けば、

```python
hello()
```

と同じように実行できる。

---

## 4. `x = hello` と `x = hello()` は違う

### 関数そのものを代入する場合

```python
x = hello
```

これは、

> `hello` 関数そのものを `x` に入れる

という意味。

---

### 関数を実行して、その戻り値を代入する場合

```python
x = hello()
```

これは、

1. `hello()` を実行する
2. その戻り値を `x` に入れる

という意味。

つまり、

```text
hello   = 関数そのもの
hello() = 関数を実行
```

と覚えるとよい。

---

# デコレータの場合

例えば、

```python
@my_decorator
def hello():
    print("こんにちは")
```

と書いた場合、実質的には、

```python
def hello():
    print("こんにちは")

hello = my_decorator(hello)
```

のような処理が行われる。

---

## 5. 右側の `hello` は元の関数

この部分、

```python
my_decorator(hello)
```

の `hello` は、

> 元の hello 関数そのもの

を指している。

`()` が付いていないので、実行しているわけではない。

元の関数そのものを `my_decorator` に渡している。

---

## 6. 左側の `hello` は代入先

```python
hello = my_decorator(hello)
```

の左側の `hello` は、

> デコレータ適用後の関数を入れる名前

になっている。

例えば、

```python
def my_decorator(func):
    def wrapper():
        print("前")
        func()
        print("後")

    return wrapper
```

なら、

```python
my_decorator(hello)
```

の戻り値は `wrapper`。

そのため、最終的にはイメージとして、

```python
hello = wrapper
```

のような状態になる。

---

## 7. デコレータ適用後の `hello`

最初は、

```text
hello
↓
元の hello 関数
```

だった。

デコレータ適用後は、

```text
hello
↓
改造後の関数（wrapper）
```

になる。

つまり、

> **`hello` という名前が、改造後の関数を指すようになる。**

---

## 8. だから `hello()` は改造後の関数を実行する

デコレータ適用後に、

```python
hello()
```

と書くと、

```text
hello
↓
改造後の関数
↓
()
↓
実行
```

となる。

つまり、

```python
hello()
```

は、

> **改造後の hello 関数を実行する**

という意味になる。

---

## 9. `hello()` を実行した瞬間にデコレータが適用されるわけではない

ここも重要。

```python
@my_decorator
def hello():
    print("こんにちは")
```

をPythonが読み込んだ時点で、すでに、

```python
hello = my_decorator(hello)
```

相当の処理は終わっている。

そのため、

```python
hello()
```

を呼ぶときには、すでに `hello` は改造後の関数を指している。

つまり、

> `hello()` を呼んだ瞬間にデコレータが後から割り込む

のではない。

正しくは、

> **`hello()` を呼ぶ頃には、すでに `hello` 自体がデコレート済みになっている。**

---

# 時系列で見る

```python
@my_decorator
def hello():
    print("こんにちは")
```

を読み込む。

まず元の関数が作られる。

```text
hello → 元のhello関数
```

次にデコレータが適用される。

```python
hello = my_decorator(hello)
```

その結果、

```text
hello → 改造後の関数
```

になる。

そのあと、

```python
hello()
```

を実行すると、

```text
改造後の関数が実行される
```

という流れ。

---

# 一番短いまとめ

```text
hello
= 関数そのもの

hello()
= 関数を実行
```

そしてデコレータを使うと、

```text
最初：
hello → 元の関数

デコレータ適用後：
hello → 改造後の関数
```

になる。

だから、

```python
hello()
```

を実行すると、

> **改造後の関数が実行される。**
