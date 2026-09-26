[SQL概要](SQLOverview) › [② データの操作](DataOperation)

# トランザクション・COMMIT・ROLLBACK

## トランザクションとは（補足）

複数の変更を、まとめて確定または取り消すための処理単位である。ここでは `BEGIN` で開始し、成功したら `COMMIT`、取り消すなら `ROLLBACK` を使う。

| 命令 | 役割 |
| --- | --- |
| BEGIN | トランザクションを開始する |
| COMMIT | 変更を確定する |
| ROLLBACK | 未確定の変更を取り消す |

### 確定する例

`users` にIDが1の行があるものとする。

```sql
BEGIN;
UPDATE users SET age = 26 WHERE id = 1;
SELECT id, age FROM users WHERE id = 1;
COMMIT;
```

### 取り消す例

次の例は前の例とは別に実行する。変更後の確認で誤りに気付いた場合を表している。

```sql
BEGIN;
UPDATE users SET age = 99 WHERE id = 1;
ROLLBACK;
SELECT id, age FROM users WHERE id = 1;
```

年齢はこのトランザクション開始前の値に戻る。すでに `COMMIT` した変更は、後から `ROLLBACK` しても戻せない。

### 複数の更新をまとめる

注文の登録と在庫の減算など、片方だけ成功しては困る処理を同じトランザクションに入れる。途中でエラーが起きた場合は、アプリケーション側でもエラーを検知し、取り消す処理を行う。

エラー後の状態や自動コミットの設定はDB・接続ライブラリによって異なる。SQLiteでも書き込みの競合が起こり得るため、エラーを無視して確定してはいけない。

参考：[PostgreSQLのトランザクション](https://www.postgresql.org/docs/current/tutorial-transactions.html)、[SQLiteのトランザクション](https://www.sqlite.org/lang_transaction.html)。

## SAVEPOINT

DBによっては `SAVEPOINT` を使って、トランザクションの途中に戻る地点を作ることができる。

```sql
BEGIN;

UPDATE users
SET age = 30
WHERE id = 1;

SAVEPOINT point1;

UPDATE users
SET prefecture = '東京都'
WHERE id = 1;
```

後半だけ取り消したい場合、

```sql
ROLLBACK TO point1;
```

とする。

その後、

```sql
COMMIT;
```

することができる。

## 自動コミット

DBやSQLクライアントによっては、SQLを1つ実行するたびに自動で `COMMIT` される場合がある。

これを **オートコミット（Auto Commit）** と呼ぶ。

例えば、

```sql
UPDATE users
SET age = 30
WHERE id = 1;
```

を実行した直後に自動コミットされる設定の場合、その変更はすぐに確定する。

この場合、あとから、

```sql
ROLLBACK;
```

しても元に戻せない。

そのため、UPDATEやDELETEを実行する際には、オートコミットの設定を把握しておくことが重要である。

---

[前：INSERT・UPDATE・DELETEの違い](SQL-Operation-Comparison) | [目次へ戻る](DataOperation) | [次：ACID特性](SQL-ACID)
