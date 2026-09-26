[SQL概要](SQLOverview) › [② データの操作](DataOperation)

# INSERT：データの追加

## INSERT

### 役割

`INSERT` は、テーブルに**新しいデータを追加する**ための命令である。

基本形は次のとおりである。

```sql
INSERT INTO テーブル名 (
    列名1,
    列名2,
    列名3
)
VALUES (
    値1,
    値2,
    値3
);
```

例えば `users` テーブルに新しいユーザーを登録する場合は次のように書く。

```sql
INSERT INTO users (
    name,
    age,
    prefecture
)
VALUES (
    '山田太郎',
    25,
    '東京都'
);
```

このSQLでは、

- `name` に `山田太郎`
- `age` に `25`
- `prefecture` に `東京都`

を登録している。

## 複数行をINSERTする

複数のデータを一度に追加できるDBも多い。

```sql
INSERT INTO users (
    name,
    age,
    prefecture
)
VALUES
    ('山田太郎', 25, '東京都'),
    ('佐藤花子', 30, '大阪府'),
    ('鈴木一郎', 22, '福岡県');
```

複数件をまとめて登録したい場合に使う。

## INSERTで列を省略する場合

テーブルの列すべてに値を入れる場合、DBによっては列名を省略できる。

```sql
INSERT INTO users
VALUES (
    1,
    '山田太郎',
    25,
    '東京都'
);
```

ただし、この書き方はテーブルの列順に依存する。

そのため、実務では次のように**列名を明示する方が安全である**。

```sql
INSERT INTO users (
    id,
    name,
    age,
    prefecture
)
VALUES (
    1,
    '山田太郎',
    25,
    '東京都'
);
```

## 検索編からの入門例：INSERT

データを追加する。

```sql
INSERT INTO users (
    name,
    age
)
VALUES (
    '山田',
    25
);
```

---

[目次へ戻る](DataOperation) | [次：UPDATE：データの更新](SQL-Update)
