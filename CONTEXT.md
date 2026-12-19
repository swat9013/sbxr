# sbxr

repo を宣言 1 枚で AI coding agent 用の隔離環境（sandbox VM）にする CLI の語彙。

## Language

### 実体

**sbxr**:
repo（path | git URL）を sandbox VM にする CLI。sandbox 構成の唯一の入口で、3 スコープの宣言を merge して VM へ適用する。
_Avoid_: sbx-repo, sbx-repo.sh（旧実装の名前）

**sandbox VM**:
Docker Sandboxes（`sbx`）の microVM。agent が動く隔離環境で、sbxr の宣言だけで構成される。起動（create / 停止後の再起動）ごとに boot が走る。
_Avoid_: sandbox（単独では sbx の概念全般と紛れる）, container

**状態ディレクトリ**:
sandbox VM ごとに host 側へ置く、作成時に確定した宣言と資材の置き場。destroy と drift 検出はこれを基準にする。
_Avoid_: cache, work dir

**出所**:
sandbox VM を作った repo の絶対 path か git URL。状態ディレクトリに記録し、同じ名前の別 repo の VM を取り違えないために使う。

**cache clone**:
git URL から作る sandbox VM のために、host 側へ clone した repo。`${XDG_CACHE_HOME:-~/.cache}/sbxr/repos/<name>/` に置き、destroy で消える。

**template**:
cache 層を焼いた sandbox VM の snapshot（sbx の template）。出所ごとに作り、cache 層の内容の hash で識別する。destroy では消さず、期限を過ぎるか新しい hash のものを作ると作り直す・消す。
_Avoid_: base image, cache image

**build 用 VM**:
template を作るためだけに一時的に立てる sandbox VM。cache 層の inputs のファイルだけを置き、template の作成が終われば撤去する。

### 宣言

**スコープ**:
宣言の層。default（CLI に同梱）→ user → repo の順に重なり、後の層ほど強いが、repo は制限付きでしか上書きできない。
_Avoid_: layer, level

**repo 宣言**:
repo root の `sbxr.yaml`。repo スコープの宣言で、repo 由来の untrusted な入力として扱う。
_Avoid_: `.sandbox.yaml`（旧名）, repo config

**user 設定**:
`~/.config/sbxr/config.yaml`。user スコープの宣言で、信頼済みの入力として扱う。
_Avoid_: global config, defaults

**確認プロンプト**（confirmation prompt）:
create の前に merge 結果を利用者に見せ、承認を得る表示。repo 宣言が untrusted であることへの防御で、`--yes` で省ける。
_Avoid_: 確認関門（旧称。decision/ と ADR の既存 file に残る）, approval gate（CI/CD の別の承認者による承認を指す）

**drift**:
状態ディレクトリにある作成時の宣言と、現在の宣言との差のうち、既存の sandbox VM が取り込まない部分。drift は再作成の合図になる。global rule は policy sync で既存の sandbox VM にも行き渡るため、drift に含めない。ただし、global rule の変更で配線が変われば、その差は drift になる（配線は作成時にしか置かれない）。
_Avoid_: 宣言全体の差

**作成時の宣言**:
create のときに確定し、状態ディレクトリに記録した宣言。記録があることが作成済みの印で、drift の基準になる。（last-applied configuration に当たる）

**診断**:
host の前提（sbx・secret ファイル・herdr・global rule）と 3 スコープの宣言を、規則に照らして全件検査すること（`sbxr doctor`）。スコープごとに独立して検査し、1 つの誤りで残りを止めない。VM の状態は見ない。
_Avoid_: lint, validate（plan と create の途中の、最初の誤りで止まる検証と紛れる）

**現在の宣言**:
いまの 3 スコープの宣言から、作成時と同じ扱い（投入方式・repo の egress を落としたか）で確定した宣言。（effective configuration に当たる）

**投入方式**:
repo を sandbox VM へ渡す方式。clone（VM 内の clone）・copy（`.git` と ignored でないファイルの複製。`.git/config` の認証設定は除く）の 2 つ。create のときに利用者が選び、git URL は clone だけ。
_Avoid_: workspace mode（sbx の用語と紛れる）

**cache 層**:
repo の source を渡す前に走らせ、template に焼くコマンド列。宣言の `template`（`run`・`inputs`）で書く。VM 内の作業ツリーの中に作ったものは template に残らない。（prebuild に当たる）
_Avoid_: init の前半

### egress

**egress 宣言**:
sandbox VM から外部へ出てよい宛先の宣言。sbxr 独自の形式で書き、実行基盤の rule へ変換される。
_Avoid_: network.json, policy file

**global rule**:
default と user 設定の egress 宣言から作られ、全 sandbox VM に常時適用される許可。
_Avoid_: default allow

**sandbox スコープ rule**:
repo 宣言の egress 宣言から作られ、その sandbox VM にだけ適用される許可。destroy で消える。

**egress 自己検証**:
create の終わりに、VM 内から許可先に届くことと許可外に届かないことを 1 往復ずつ確かめる確認。VM 直下から確かめ、VM の中で agent と Docker が使えることを確かめた後に、VM の中の container からも確かめる（decision/0031）。通らなければ作成時の宣言を書かない。

**proxy の拒否応答**:
許可外の宛先への通信に実行基盤の proxy が返す応答（状態コード 403 と、body の 1 行目の `Approval required for <宛先>.`（どの rule にも当たらず承認待ちになった）か `Blocked by local rule for <宛先>`（deny rule に当たった））。egress 自己検証は、VM 直下からはこれだけを「届かない」とみなす（decision/0016）。proxy を使わない container からは、名前解決の拒否と接続の切断も「届かない」とみなす（decision/0031）。

### secret

**secret ファイル**:
`~/.config/sbxr/secrets.env`。secret の値の唯一の取得元。
_Avoid_: keychain, `.sbox/env`

**secret 定義**:
`secret_defs.<name>`。注入方式、secret ファイルのキー、注入先 host、VM に見せる環境変数名、秘密でない付随値（vars。ADR 0003）を束ねる。値を除くすべてが作成時の宣言に記録され、drift で比べられる（作成時に記録された項目だけを比べる）。default と user スコープだけが持てる。

**secret 要求**:
`secrets` に secret 定義の名前を並べて配線を求めること。全スコープで書け、user スコープの要求は全 sandbox VM への常時要求になる。

**配線**:
secret 要求のうち、注入先 host がすべて egress 宣言で許可されたものを、sandbox スコープの secret として実行基盤に置くこと。許可は、実行基盤にある rule ではなく宣言で判定する。（secret binding に当たる）

**credential injection**:
VM には置換用の仮の値（placeholder）だけを入れ、実値は host 側の proxy が通信時に差し込む方式。実値は VM に入らない。
_Avoid_: placeholder 注入（旧称。decision/ と ADR の既存 file に残る）, env 注入

**注入方式**:
credential injection の注入先と VM の環境変数名を誰が決めるかの区別。sbx 組み込み service（sbx が知る service の名前を書き、注入先と環境変数名は sbx が決める）と、host 指定（注入先 host と環境変数名を secret 定義に書く。sbx の custom secret に当たる）の 2 つ。
_Avoid_: placeholder 注入（旧称。host 指定だけを指して使われた）, custom（単独では何が custom かを言わない）

### VM 内の構成

**VM 内の作業ツリー**:
sandbox VM 内の agent が作業する repo の置き場。投入方式によらず、create 時の host 側 repo（git URL ならその時点の cache clone）と同じ path にある。利用者が VM に入ったときの作業の起点。
_Avoid_: workspace（sbx の用語、image の既定 cwd `~/workspace` と紛れる）, repo の root

**agent runtime profile**:
sandbox VM 内の agent（Claude Code）の設定。宣言の `profile` と、有効にした herdr 連携から作られ、host 側の個人設定は持ち込まない。
_Avoid_: dot_claude, host settings

**materialize**:
agent runtime profile と git identity を VM 内へ書き出す段階。

**init**:
create 時に 1 回だけ VM 内で走るコマンド列。

**boot**:
sandbox VM の起動ごとに VM 内で走るコマンド列。起動で消える状態（daemon など）を戻す。走るのは作成時に確定した内容。
_Avoid_: startup（sbx kit の用語）, resume hook

**起動時の処理**:
sandbox VM の起動ごとに、VM の中の kit が順に走らせる段の全体。herdr 連携の段と boot の再生を含む。sbxr の外での起動でも走る。結果は VM 内の log に残り、create と start が log の最後の回を読む（decision/0009・0033）。

**run**:
create と start の終わりに、VM 内の作業ツリーで裏で始めるコマンド列。agent の非対話の実行や script を置く。sbxr は終わるのを待たない。走るのは作成時に確定した内容で、sbxr の外での起動では始まらない。
_Avoid_: entrypoint（VM の主プロセスを指す）, cache 層の `template.run`（template に焼くコマンド列で、別のもの）

### herdr 連携

**herdr 連携**:
sandbox VM に herdr を入れ、host の herdr から VM 内の agent を扱えるようにする opt-in の支援機能。user 設定でだけ有効にできる。

**herdr machine**:
herdr 連携を有効にした sandbox VM が、host の herdr に登録される接続先。create で登録し、stop で無効化し、start で有効に戻し、destroy で解除する。
_Avoid_: remote, host entry

### sandbox VM の状態

sbxr から見た 1 つの sandbox VM の状態とイベント。遷移の正本は `docs/design/sbxr/statechart.puml`。

**未作成**:
状態ディレクトリも VM も無い。

**作成途中**:
状態ディレクトリはあるが作成時の宣言が無い（create が途中で止まった）。VM が稼働していれば作成途中・稼働、止まっているか無ければ作成途中・停止。create はやり直さず、destroy を促す。

**稼働中** / **停止中**:
作成時の宣言があり、VM が稼働している / 止まっている。

**VM 消失**:
作成時の宣言はあるが、VM が sbxr の外で撤去されている。destroy で片付ける。

**管理外**:
状態ディレクトリの無い VM。sbxr はどのコマンドでも触らない。（unmanaged resource に当たる）

**別出所**:
同じ名前の状態ディレクトリが別の出所のもの。sbxr はどのコマンドでも触らない。

**外部起動** / **外部停止** / **外部撤去**:
sbxr の外（sbx exec・herdr の再接続 / sbx stop / sbx rm）で VM が起動・停止・撤去されること。（out-of-band change に当たる）
