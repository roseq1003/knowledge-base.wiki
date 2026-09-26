[SQL概要](SQLOverview) › [② データの操作](DataOperation)

# DELETE：データの削除

## DELETE

### 役割

`DELETE` は、テーブルから**行を削除する**ための命令である。

基本形は次のとおりである。

```sql
DELETE FROM テーブル名
WHERE 条件;
```

例えばIDが1のユーザーを削除する場合は次のように書く。

```sql
DELETE FROM users
WHERE id = 1;
```

## DELETEとWHEREの注意

`DELETE` でも `WHERE` は非常に重要である。

次のSQLを書くと、

```sql
DELETE FROM users;
```

`users` テーブルのすべての行が削除される。

そのため削除前には、

```sql
SELECT *
FROM users
WHERE id = 1;
```

で対象を確認してから、

```sql
DELETE FROM users
WHERE id = 1;
```

を実行する方が安全である。

## 検索編からの入門例：DELETE

データを削除する。

```sql
DELETE FROM users
WHERE id = 1;
```

`WHERE` を忘れると全行削除になる可能性があるため、注意が必要である。

---

[前：UPDATE：データの更新](SQL-Update) | [目次へ戻る](DataOperation) | [次：INSERT・UPDATE・DELETEの違い](SQL-Operation-Comparison)
