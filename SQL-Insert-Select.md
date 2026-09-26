[SQL概要](SQLOverview) › [③ 表の結合と副問い合わせ](TableMerge)

# 検索結果の登録：INSERT ... SELECT

## 副問い合わせを含むINSERT

### INSERT ... SELECT

`INSERT` では、`VALUES` の代わりに `SELECT` の結果を登録できる。

基本形：

```sql
INSERT INTO 登録先テーブル (
    列1,
    列2
)
SELECT
    列1,
    列2
FROM 元テーブル
WHERE 条件;
```

## INSERT ... SELECTの例

例えば、

```text
users
```

の中から20歳以上のユーザーを、

```text
adult_users
```

に登録するとする。

```sql
INSERT INTO adult_users (
    user_id,
    name
)
SELECT
    id,
    name
FROM users
WHERE age >= 20;
```

この場合、

```text
SELECTの結果
↓
INSERTされる
```

という動作になる。

## 集計結果をINSERTする

例えば、都道府県ごとのユーザー数を集計して別テーブルに保存する場合、

```sql
INSERT INTO prefecture_statistics (
    prefecture,
    user_count
)
SELECT
    prefecture,
    COUNT(*)
FROM users
GROUP BY prefecture;
```

と書ける。

つまり、

```text
SELECT
↓
集計
↓
その結果をINSERT
```

という処理である。

## VALUES内で副問い合わせを使う

`VALUES` の中に副問い合わせを利用する方法もある。

例えば、

```sql
INSERT INTO statistics (
    user_count
)
VALUES (
    (
        SELECT COUNT(*)
        FROM users
    )
);
```

この場合、

```text
SELECT COUNT(*)
FROM users
```

の結果を `user_count` に登録する。

ただし、複数行を登録する場合は `INSERT ... SELECT` の方が分かりやすい場合が多い。

---

[前：インラインビューの実践例](InlineView) | [目次へ戻る](TableMerge) | [次：JOINと副問い合わせの使い分け](SQL-Join-Selection)
