# 0037. git URL の VM の作業場所は新旧とも作成時の定義から読む

- Status: Accepted
- Date: 2026-12-19

[ADR 0009「git URL の VM の作業場所は Runtime が作成時の定義から読み戻す」](../../../adr/0009-worktree-from-sandbox-definition.md) を参照。

## 見直し条件

置かない（定義の読み取りに失敗した件数から、記録を二重にした場合の不一致の件数は測れない）。
