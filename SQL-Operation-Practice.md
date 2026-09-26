[SQL概要](SQLOverview) › [② データの操作](DataOperation)

# 更新処理の手順・まとめ

## 更新処理で安全に作業する流れ

UPDATEやDELETEを実行するときは、次の流れを意識すると安全である。

```text
① SELECTで対象を確認

② トランザクション開始

③ UPDATEまたはDELETEを実行

④ 結果を確認

⑤ 問題なければCOMMIT

⑥ 問題があればROLLBACK
```

例：

```sql
SELECT *
FROM users
WHERE id = 10;
```

対象が正しいことを確認する。

```sql
BEGIN;
```

更新する。

```sql
UPDATE users
SET age = 35
WHERE id = 10;
```

問題がなければ、

```sql
COMMIT;
```

間違っていた場合は、

```sql
ROLLBACK;
```

する。

## INSERT・UPDATE・DELETE・トランザクションの関係

```text
INSERT
UPDATE
DELETE
    ↓
データを変更する命令
    ↓
トランザクションの中で実行
    ↓
成功
    ↓
COMMIT
    ↓
変更確定
```

失敗した場合は、

```text
INSERT
UPDATE
DELETE
    ↓
エラー
    ↓
ROLLBACK
    ↓
変更取消
```

となる。

## 全体のまとめ

### データ変更

```text
INSERT
新しいデータを追加する

UPDATE
既存データを変更する

DELETE
既存データを削除する
```

### トランザクション

```text
BEGIN
処理開始

COMMIT
変更確定

ROLLBACK
変更取消
```

### ACID

```text
Atomicity
全部成功または全部失敗

Consistency
データの一貫性を守る

Isolation
同時処理を適切に分離する

Durability
確定したデータを保持する
```

### ロック

```text
同じデータを
複数処理が同時に変更して
問題が起きることを防ぐ
```

## 最低限覚えておきたいSQL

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

```sql
UPDATE users
SET age = 26
WHERE id = 1;
```

```sql
DELETE FROM users
WHERE id = 1;
```

```sql
BEGIN;

UPDATE users
SET age = 30
WHERE id = 1;

COMMIT;
```

取り消す場合：

```sql
BEGIN;

UPDATE users
SET age = 30
WHERE id = 1;

ROLLBACK;
```

更新前に対象を確認する習慣も重要である。

```sql
SELECT *
FROM users
WHERE id = 1;
```

特に `UPDATE` と `DELETE` は、`WHERE` を付け忘れると大量のデータを書き換えたり削除したりする可能性があるため、十分に注意する必要がある。

---

[前：ロック・デッドロック](SQL-Locks) | [目次へ戻る](DataOperation)
