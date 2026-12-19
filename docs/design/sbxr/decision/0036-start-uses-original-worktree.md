# 0036. start は create で決まった VM 内の作業ツリーを使う

- Status: Accepted
- Date: 2026-12-19

## 決定

git URL の VM では、作成後に host の `XDG_CACHE_HOME` が変わっても、start は作成時の VM 内の作業ツリーで再開する。対象は run、`--attach`、herdr machine の再登録手順の `--cwd` である（[UC10](../usecases.md#uc10-止めた-sandbox-vm-を起こし直す)）。

[decision/0032](0032-start-reregistration-steps-reopen-workspace-at-worktree.md) のうち、手順に示す path を start 時の `<repo>` から求める決定を git URL の場合に限って置き換える。登録し直す手順と、稼働中の VM で run を再開しない規則は変えない。

## 根拠

同じ git URL を指定しても、次に clone する場所は変わりうる。既存の VM 内の作業ツリーは [decision/0014](0014-vm-worktree-at-host-path-and-herdr-starts-there.md) で作成時に決まった場所に残る。

## 却下した代替案

- 現在の cache clone の path と異なれば止める。作業場所が分かっていても、利用者が host の設定を戻すまで再開できない。

## 見直し条件

置かない（実行の記録にある作業場所だけでは、利用者が再開を望んだ場所との一致を測れない）。
