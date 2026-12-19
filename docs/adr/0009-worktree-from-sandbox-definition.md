# git URL の VM の作業場所は Runtime が作成時の定義から読み戻す

Status: accepted (2026-12-19)

git URL は sandbox VM の出所を識別する。VM 内の作業ツリーの path は、create のときに host のどこへ clone したかで決まる。状態ディレクトリと出所が同じでも、現在の `XDG_CACHE_HOME` から計算した path は作成時と異なりうる。

## Runtime の契約

- [UC10](../design/sbxr/usecases.md#uc10-止めた-sandbox-vm-を起こし直す) の手順 2 で、Runtime は対象の名前と状態ディレクトリを受け、作成時の VM 内の作業ツリーの絶対 path か、確定できない理由を返す。VM を起こす必要はない。
- Sbx adapter は状態ディレクトリの `sbxenv.yaml` を読む。ファイルの欠損・読み取り失敗、YAML の破損、`name` と対象の名前の不一致は失敗とする。
- `workspace.path` は create が書く正規化済みの絶対 path に限る。空、相対 path、NUL を含む値、`filepath.Clean` で文字列が変わる値は拒否する。末尾の 3 要素は順に `sbxr`、`repos`、対象の名前と完全に一致する必要がある。
- 例えば `/A/missing/../sbxr/repos/app` は、正規化すれば妥当な形になるが、元の値のままでは途中のディレクトリをたどれない場合がある。補正せずに失敗を返す。現在の cache root との一致や host 上の clone の存在は求めない。
- この path の用途は VM 内の作業場所の指定に限る。host の削除対象の決定には使わない。
- 実行基盤の定義の形式は adapter の内側に保つ（[ADR 0006](0006-assets-written-to-per-sandbox-state-dir.md)）。in-memory の adapter でも定義から同じ値を返し、契約を共通の test で確かめる（[ADR 0005](0005-sbx-only-runtime-behind-interface.md)）。

## 定義の復元

状態ディレクトリには、その VM を作ったときの定義が残っていると仮定する。出所の照合は別 repo の取り違えを防ぐが、出所を残したまま同名の別 VM の定義だけを戻した場合、名前と path の検査では由来を区別できない。元の定義を入手できない場合の復元は保証しない。

## 記録の互換性

[v0.1.0 の定義](../../cmd/sbxr/testdata/v0.1.0/app/sbxenv.yaml) にも作成時の path がある。新旧ともこの定義を使うため、状態ディレクトリの移行は不要である。作成時の宣言と drift の比較対象は変わらない。

## 却下した代替案

- 新しい VM だけ作成の記録に path を足す。旧版のために定義を読む処理が残り、新版では同じ path の記録が二つに増える。herdr 連携の有無を kit から推定していた場合（[ADR 0007](0007-herdr-as-opt-in-dedicated-key.md)）と違い、ここでは実際に作成に渡した path そのものを読める。
- sandbox 側で env 定義を直接読む。実行基盤ごとの書式が Runtime の外へ漏れる。
