# Sens 手元版(v0.7)の導入 —— macOS / Apple Silicon

[English summary](#english)

## Built with Meta Llama 3

本ソフトウェアは、利用者ご自身が取得する Meta Llama 3 を用いて観測を行います。Meta Llama 3 は Meta Llama 3 Community License のもとで提供されます。
**この配布物に Llama 3 の重みは入っていません。** 重みは `sens models` が HuggingFace から取得し、
その前に**利用者ご自身が** Meta の利用条件に同意してログインしている必要があります(Sens は代わりに同意しません)。


## 要るもの

- Apple Silicon の Mac(メモリ 36 GB 以上)
- **macOS 14 以降**(v0.7 から。観測の計算の部品が、それより前の macOS では動きません)

## 入れ方

ターミナルに次の 1 行を貼ってください(v0.7 から)。

```bash
/bin/bash -c "$(curl -fsSL https://github.com/ecri0/sens-node-lite/releases/latest/download/get-sens.sh)"
```

`get-sens.sh` は、配布物とそのハッシュを GitHub の Release から取り、照合してから展開し、`install.sh` を走らせます。
ハッシュが合わなければ、何も入れずに止まります。展開した一時フォルダは、終わったら消します。
**この版の配布物には、Apple の署名と公証がありません**(後の版で付ける予定です)。ハッシュは配布物と同じ Release から取るので、確かめられるのは、途中で欠けたり取り違えたりしていないことまでです。配布元の GitHub の頁(`ecri0/sens-node-lite`)から取ったことを、ご自身で確かめてください。
配布物を自分で取って展開した場合は、`bash <配布物>/packaging/macos/install.sh` でも入れられます。
観測を手元で行わない場合は、`--without-observer` を足すと観測の部品(torch など)を入れません。取得は約 90 MB です。後から `sens models` を実行すると、観測の部品とモデルが入ります。

## 入れるもの

| ファイル | 役割 |
|---|---|
| `install.sh` | 導入。**同意**(利用規約・プライバシーポリシー・AI に関する注意事項を示し、同意と 18 歳以上かを尋ねる。外へ通信する前)→ uv(公式リリースをハッシュで照合)→ Python 3.11 → コード → API・観測・MCP（AI のアプリと、Sens のような道具をつなぐ共通の決まり）の server の 3 つの環境 → 頻度表 → `sens` |
| `get-sens.sh` | 1 行の導入(v0.7 から)。Release から配布物とハッシュを取り、照合して展開し、`install.sh` を走らせる。外へ通信するのは GitHub(この Release)だけ |
| `consent.sh` | 導入時の同意を尋ねて手元に記録する(`install.sh` と `sens consent` が使う)。記録は運営者に送りません |
| `sens` | `login`(HuggingFace にログインする)/ `models`(モデルを取る)/ `start` / `status` / `stop` / `cli` / `migrate`(保存形式の更新)/ `consent`(同意をやり直す)/ `mcp`(AI のアプリにつなぐ・外す) |
| `lock/api.txt` / `lock/sae.txt` / `lock/mcp.txt` | 依存の固定リスト(`mcp.txt` は v0.7 から。MCP の server の環境で、API と重なる依存は `api.txt` と同じ版)(`api.txt` は手元の `.venv` から、`sae.txt` は頻度表を作った走行の環境から書き出した)。2026-10-23 から各項目に sha256 を持ち、`install.sh` は `--require-hashes` で入れる(一致しなければ導入が止まる)。2026-11-14 から `--only-binary :all:` も付け、組み立て済みの wheel だけを入れる(ソースから組み立てる依存が混ざると、Xcode のある開発機では通り Xcode の無い Mac で止まるので、開発機でも止める)。2026-12-25 の lock の 119 件は、どれも lock のハッシュと一致する、macOS 14 の arm64・Python 3.11 で入る wheel を持つ(PyPI の目録で照合) |
| `build-bundle.sh` | 配布物を git の版から作る(配布物には入らない) |
| `THIRD_PARTY_NOTICES.txt`(配布物の根) | 想起エンジン（ためた観測から、問いに近いものを呼び出す部分。wheel）と画面に組み込まれる第三者のソフトウェアの権利表示とライセンス文。`build-bundle.sh` が組み立てのたびに `third_party_notices.py` で作り直す |
| `third_party_notices.py` | 上の一覧を作る(crate は `cargo metadata`、画面の部品はビルドが束に入れた module の一覧から。ネットワークに出ない) |

## 頻度表(背景除去)

`data/feature_counts_full.json` は **公開コーパス(FineWeb-Edu)を観測して、feature（公開の辞書が持つ、番号の付いた特徴）ごとに、それが現れた chunk（文章を短く区切った一片）の数を数えた表**です。
**この頻度表は FineWeb-Edu(HuggingFaceFW/fineweb-edu、ODC-By)から計算しました。** feature 番号と件数の集計であり、原文を含みません。
文章は 1 文字も入っていません。**どの走査から作った表か**は `summary.population_id` に書いてあり、`install.sh` は **これが無い表を置きません**。
あなたの観測から数える「局所背景」(`local_background.json`。観測が 200 件に達したときと、その後 2 倍になるたびに、API が裏で数えます)とは別物で、Sphere（あなたの観測をまとめて持つ入れ物）を削除しても変わりません。

## 置く場所

すべて `$SENS_HOME`(既定 `~/Library/Application Support/Sens`)の中。HuggingFace のモデルとトークン(`~/.cache/huggingface`)と、`sens mcp --install` を実行したときの Claude Desktop の設定とその控え(下の「AI のアプリにつなぐ」)を除き、この外には置きません。

```
runtime/   uv・Python・取得したパッケージ
env/api    API の環境        env/sae  観測の環境(依存の固定を壊さないため分ける)
app/       コード(src/ と観測の常駐プロセス)と、同意した文書の写し(app/docs/legal/)
consent/   導入時の同意の記録(日時・答え・文書の sha256。運営者には送らない)
data/      Sphere と頻度表     logs/  run/
bin/       sens コマンド
```

モデルは HuggingFace の標準のキャッシュ(`~/.cache/huggingface`、`HF_HOME` で変えられる)。

## 手順(利用者)

配布物(`sens-v0.7.2-<commit>-macos-arm64.tar.gz`)と照合の値(sha256、64 文字)を受け取り、展開した中で **引数なしで** 走らせます。
照合の値は、照合用の `.sha256` のファイルか、案内のメールの本文で渡します(リンクで受け取るときは、ファイルは tar.gz だけです)。
下の `<commit>` は、受け取ったファイルの名前の 8 文字に読み替えます(例: `sens-v0.7.2-33aba221-macos-arm64.tar.gz` なら `33aba221`)。`<sha256>` は受け取った照合の値に読み替えます。
引数なしなら、`install.sh` は最初に中身のハッシュ(`SHA256SUMS`)を照らし、配布物の wheel・頻度表・画面をそのまま使います。

```bash
echo "<sha256>  sens-v0.7.2-<commit>-macos-arm64.tar.gz" | shasum -a 256 -c && tar -xzf sens-v0.7.2-<commit>-macos-arm64.tar.gz   # 「OK」と出れば正しいファイル。値と名前のあいだは空白 2 つ
bash sens-v0.7.2-<commit>-macos-arm64/packaging/macos/install.sh
export PATH="$HOME/Library/Application Support/Sens/bin:$PATH"   # このウインドウでだけ効く。毎回使うならシェルの設定ファイルに 1 行足す
sens models     # 先に下の「HuggingFace へのログイン」を済ませる。約 19 GB(Llama-3-8B 約 15 GB + 公開の辞書（SAE）の 24 層目 約 4 GB)
sens start      # 画面と API 127.0.0.1:8787。観測(127.0.0.1:8788)は「文で探す」で必要になったときに読み込む(--sae ですぐ読み込む)
open http://127.0.0.1:8787/   # 画面(Sphere を作る・観測の起動と停止も画面から)
```

照合用の `.sha256` のファイルが手元にあるなら、1 行目の照合は `shasum -a 256 -c sens-v0.7.2-<commit>-macos-arm64.tar.gz.sha256` でも同じです(ファイルと同じフォルダで)。

### 同意

`install.sh` は、何かを取りに行く前に、利用規約・プライバシーポリシー・AI に関する注意事項の場所を示し、2 つを尋ねます。

- 3 つを読み、同意するか(「同意する」/「同意しない」/「読む」= その場で順に表示)
- 18 歳以上か(「はい」/「いいえ」。自己申告で、確かめる手段はありません)

文書と問い、導入のあいだに端末に出る文は、日本語と英語があります。Mac の言語の設定(システム設定 → 一般 → 言語と地域)のいちばん上が日本語なら日本語、ほかの言語なら英語で出ます。
問いのところで `en` か `ja` と入力すれば切り替わります。どちらの言語の文書に同意したかも、記録に残ります。日本語の文書が正文です。

どちらかが「いいえ」なら、部品(uv・Python・依存のパッケージ)を取らずに止まります。答えは `$SENS_HOME/consent/install-consent.json` にだけ残し、運営者には送りません。
文書は配布物の `docs/legal/` にもあり、導入した後は `app/docs/legal/` で読めます。
`sens start` などは起動のたびにこの記録を見ます。記録が無ければ止まります(`sens consent` で読んで同意する)。`sens stop`・`sens status` は止まりません。
前に同意していて、その後に文書が改まったとき(同意し直すまでの間)は、**書き出しと削除は残します**(規約 §14「既に付与された権利を遡って縮減しません」):
`sens start` は、改まった文書の名前と最終更新の日付を出し(画面のいちばん上にも同じ知らせが出ます)、画面を「見る・書き出す・消す(Sphere と、あなたの語彙 = あなたが付けた名前・宣言・好み)・忘れる」だけで起こし(観測は起こさない)、`sens export`・`sens migrate`・`sens cli spheres` は動きます。
観測・取り込み・想起・外へ渡す・`sens models`・`sens import` は、`sens consent` で同意し直すまで止まります。

⚠️ `--source <コードの場所>` は**開発用の形**です(repo から入れる)。中身のハッシュを照らさず、画面(`static/`)も付きません。

### HuggingFace へのログイン

1. https://huggingface.co/meta-llama/Meta-Llama-3-8B で、Meta の利用条件に同意する
2. https://huggingface.co/settings/tokens で **Read** のトークンを作る
3. 次を実行し、トークンを貼り付けて Return を押す(⌘V で貼っても**何も表示されません**)。導入した場所のコマンドなので、引用符ごと打ちます:

```bash
"$HOME/Library/Application Support/Sens/bin/sens" login
```

トークンは HuggingFace の道具が `~/.cache/huggingface/`(`HF_HOME` を設定していればその下)に保存します。**手元版はトークンを読まず、運営者に送りません。**

### 送信の既定(2026-10-18)

`sens` は、モデルの取得・API・観測のどれを起こすときも次を渡します。
- `HF_HUB_DISABLE_TELEMETRY=1` / `DO_NOT_TRACK=1` —— HuggingFace から取るときの要求に、Python や torch などの版の情報を載せない
- `HF_HUB_DISABLE_UPDATE_CHECK=1` —— HuggingFace の道具が、新しい版があるかを PyPI に尋ねるのを止める
- `SENS_OBSERVER_SHADOW=0` —— 開発用の記録(Semantic Observer)を止める
- API は `--no-access-log` で起こす —— アクセスの記録(URL)を `logs/api.log` に書かない

## 書き出しと取り込み

**画面から**: Sphere を開いて「書き出し」のタブで ZIP に保存し、Sphere の一覧の「書き出したファイルを取り込む」で取り込みます。
保存先はブラウザが決めます(多くは「ダウンロード」フォルダ)。画面の「ブラウザに渡しました」は、ZIP をブラウザに渡したところまでを言います(画面はブラウザが保存したかを知りません)。取り込む前に、保存先にファイルがあることを確かめてください。

**命令から**:

```bash
sens export                    # Sphere を今いるフォルダに保存する(ZIP)。同意の 1 枚を出し、「同意する」と入力して書き出す
sens export --sphere <ID>        # どの Sphere かを選ぶ(ID は sens cli spheres で見られる。書かなければ観測が最も多いもの)
sens export --since 2026-10-01 --until 2026-10-31   # 一部だけ(この書き出しは取り込めません)
sens import <ZIP>              # 書き出したファイルを取り込む。同じ Sphere が在るときは止まり、何も書きません
```

- 同意は端末での入力でだけ受けます。パイプや自動の実行からは書き出しません。
- 同じ名前のファイルがあるときは上書きしません。

## 更新

**更新を確かめるための外への通信はありません。** 新しい版は、配布物を受け取ってから導入をやり直します。

```bash
sens stop
# 新しい配布物を、上の「手順」の 1 行目と同じく照合の値で確かめてから展開し
bash <新しい配布物>/packaging/macos/install.sh
sens migrate --dry-run        # 保存形式が変わるかを見る。数えるだけで何も変えない
sens migrate --keep-backup    # 変わると出て、前の版に戻す道を残したいとき。バックアップ → 変換 → 件数の検算
sens start
```

**0.7.1 → 0.7.2 は、保存形式が変わらない更新です。** `sens stop` で止めてから、導入の 1 行をもう一度貼ってください。同意とモデルの取り直しは要りません。

- 直したこと: AI に渡すテキストで、日本語の文字や英字、`_` にすぐ続けて書いたマイナンバー・社会保障番号(米国)・IP アドレス・区切りの無い 15 桁のカード番号(34 か 37 で始まるもの)を、伏せずに渡すことがありました(例:「番号は123456789012です」)。前後に空白や、`_` 以外の記号を入れて書いたものは、これまでも伏せていました。すでに AI に渡したものは、更新しても取り戻せません。メールアドレス・電話番号・16 桁のカード番号は、日本語にすぐ続いていても伏せていました。
- 直したこと: 手元版の API に送って取り込んだ記録を書き出すと、発した人・入り方・発話の時刻の印が抜けていました。元の Sphere の印は残っているので、更新した後に書き出し直せば入ります。画面から入れた記録には、もともとこの印が無いので、書き出し直す必要はありません。

**0.7.0 → 0.7.1 は、保存形式が変わらない更新です。** `sens stop` で止めてから、導入の 1 行をもう一度貼ってください。同意とモデルの取り直しは要りません。

- 直したこと: 書き出した Sphere を取り込んだとき、取り込んだ記録の概念に名前を付けられず、付けてあった名前も出ませんでした。0.7.0 で取り込んだ記録も、更新するだけで直ります(取り込み直しは要りません)。

**0.6 → 0.7 は、保存形式が変わる更新です**(一覧 `spheres.json` の `schema` が `sphere-store/3` → `sphere-store/4`。観測を `observations/<Sphere>/<月>.jsonl` に分けて置くようになったため)。

- **`sens migrate` を走らせなくても、0.7 はそのまま開けます。** 起動して読むだけでは、一覧も観測も書き換えません。観測を 1 件足すか、Sphere の一覧に触れる操作(作る・消す・忘れるなど)をした時に、一覧の版の値だけが `/4` になります。既にある観測の行は書き換えません。
- **一度 `/4` になると、0.6 では開けません**(0.6 は起動の途中で「schema が違います」と出して止まります。観測は消えていません)。戻す道を残すなら、**0.7 を初めて使う前に** `sens migrate --keep-backup` を走らせてください。

**0.6 で作った Sphere はそのまま残り、新しい文は新しい Sphere に入れます。** 0.7 では観測の計算の部品を新しくしました。いまの版の観測が前の版と同じになるとは確かめられていないので、1 つの Sphere の中では混ぜません。

- 0.6 で作った Sphere は、これまでどおり見る・探す・AI に渡す・書き出す・消すことができます。0.6 で書き出したファイルを取り込んだ Sphere も同じです。
- 0.6 で作った Sphere を開いて文を入れようとすると、「新しい Sphere を作る」のボタンが出ます。前の Sphere の文を観測し直すことは、自動ではしません。
- 自分で付けた名前は、前の Sphere でも新しい Sphere でも使えます。
- macOS 14 より前の Mac では、0.7 の導入は途中で止まります。0.6 はそのまま使えます。

- `install.sh` はやり直しに耐えます: コードと画面は隣に全部写してから入れ替え、2 つの環境は上書き(`--allow-existing`)、**`data/` の記録には触れません**(頻度表だけは配布物の版に置き換えます。前の表は `data/feature_counts_previous/` に残し、前の版で観測した Sphere に使います)。
- 更新が途中で止まったら、もう一度 `install.sh` を走らせてください。それまでは前の版か新しい版のどちらかで、記録はそのまま開けます。
- `sens migrate` は検算が一致したらバックアップ(`data/sphere.backup-<日時>`)を消します。`--keep-backup` で残せます(付けず、変わるのが一覧の版だけなら、バックアップは作りません)。
  **残したバックアップは、その場所に置いたままなら Sphere の削除がその中にも同じ規則で及びます。動かしたり名前を変えたりすると、削除の外になります。**

### 前の版に戻す

**保存形式が変わらない版どうしなら**、前の版の配布物で導入をやり直すだけで戻ります(`data/` には触れません)。

```bash
sens stop
bash <前の版の配布物>/packaging/macos/install.sh
sens start
```

**保存形式が変わる版(0.6 → 0.7 など)からは、上だけでは戻りません。**
前の版のコードは、自分より新しい形式で書かれた記録を推測して読まず、起動の途中で止まります。戻せるのは、更新のときにバックアップを残した場合だけです。

1. 新しい版を初めて使う前に `sens migrate --keep-backup` でバックアップ(`data/sphere.backup-<日時>`)を残しておく。
2. 戻すときは次のとおりにする。

```bash
sens stop
cd "$HOME/Library/Application Support/Sens/data"
mv sphere sphere.newer-$(date +%Y%m%d%H%M%S)     # 新しい形式の記録をよける
mv sphere.backup-<日時> sphere                     # バックアップを元の場所へ
bash <前の版の配布物>/packaging/macos/install.sh
sens start
```

- 更新の後に足した観測・想起・書き出し・判断の記録は、戻した側には入っていません。
- よけた `sphere.newer-<日時>` は**名前を変えたので Sphere の削除の外**です。要らなくなったら `rm -rf` で消してください。
- 戻す必要がなくなったら、残したバックアップも消してください(バックアップには、消したはずの記録が残りえます)。

### 保存先の一覧(`spheres.json`)だけが無くなったとき

観測の行があるのに一覧だけが無いと、`sens start` は「API が止まりました」と理由を出して止まります(0 件の空の保存先としては開きません)。
**一覧のバックアップは自動では作っていません** —— 1 つ前の一覧には、消した Sphere の名前や忘れた観測の印が残るためです。
バックアップ(Time Machine など)から `data/sphere/spheres.json` を戻してから、もう一度 `sens start` を実行してください。

### ポートが使われているとき

`sens start` が「ポート 8787 は、別のアプリが使っています」と出したら、そのアプリを終わらせるか、`SENS_API_PORT=8790 sens start` のように別の番号で起こしてください(以後の `sens` の操作にも同じ番号を付けます)。

## 不具合の連絡

不具合は **info@sens-thread.io** へメールでお知らせください。

- 書いてほしいこと: 配布物の名前(`sens-v0.7.2-<commit>-macos-arm64`)、macOS の版、何をしたら、何が起きたか、画面や `sens` の表示。
- 🔴 **あなたの文章・Sphere の記録・書き出したファイルは送らないでください。** 運営者はそれらを受け取りません(利用規約 §3・§13)。
- ログ(`~/Library/Application Support/Sens/logs/`)を添えるときは、中を読み、送ってよいものだけにしてから添えてください。

## AI のアプリにつなぐ(MCP、v0.7)

Claude Desktop から、Sens に文脈を頼めるようにします。

```bash
sens mcp --install   # Claude Desktop の設定に Sens の 1 項目を足す(元の設定の控えを同じフォルダに取る)
sens mcp             # 今つないでいるかを見る
sens mcp --remove    # 外す(MCP の鍵も消す。鍵は使えなくなります。控えに古い値が残っても)
```

- 足した後に Claude Desktop を終了して開き直すと、Sens の道具「Sens に文脈を頼む」「確認された文脈を受け取る」が出ます。
- 道具を使うときは、先に `sens start` で手元版を動かしておきます。**AI のアプリが頼んでも、何も渡りません。** 手元版の画面で中身を確かめて同意したものだけを、AI のアプリが 1 回だけ受け取れます。
- 書くのは Claude Desktop の設定(`~/Library/Application Support/Claude/claude_desktop_config.json`)の `mcpServers` の `sens` の項目だけです。ほかの設定は変えません。設定が読めない形のときは何も書かずに止まります。Claude Desktop が入っていないときも止まります。
- 設定には MCP の鍵が入ります(この鍵で呼べるのは、頼みを作ることと、確認された文脈を受け取ることだけ)。鍵は `$SENS_HOME/mcp/key` にも置き、どちらも持ち主だけが読める権限にします。
- MCP の server は、この Mac の手元版(127.0.0.1)にだけつなぎます。手元版も MCP の server も、運営者やほかの宛先には送りません。承認したものは、あなたの AI のアプリが、あなたのアカウントで、その提供元に送ります。
- 受け取った文脈をどう扱うか(学習に使うか、どれだけ保存するか)は、AI のアプリの提供元の方針と、あなたとその提供元の契約によります。設定はご自身で確かめてください。
- 足すときと外すときに、元の設定の控え(`claude_desktop_config.json.sens-backup-<日時>`)を同じフォルダに作ります。控えは `sens mcp --remove` でも、手元版を取り外しても消えません。
- 道具の呼び出しの記録(時刻・道具の名前・頼みの番号・結果・かかった時間、失敗したときはその理由)は `$SENS_HOME/logs/mcp_audit.jsonl` に残ります。渡した中身は含みません。Sphere を削除しても、この記録は消えません(手元版を取り外すと消えます)。

## 取り外し

HuggingFace のトークンも消すときだけ、**導入先を消す前に**ログアウトします(ログアウトの道具は導入先の中にあります。0.6 のログインのときに git の資格情報にも入れた場合は、その保管先からも消す)。モデルとログインを残すなら、この枠は飛ばします:

```bash
HF_HUB_DISABLE_UPDATE_CHECK=1 "$HOME/Library/Application Support/Sens/env/sae/bin/hf" auth logout
```

導入先を消します:

```bash
sens mcp --remove   # AI のアプリにつないでいたら、先に外す
sens stop
rm -rf "$HOME/Library/Application Support/Sens"     # コード・環境・記録・ログ・バックアップのすべて(取り消せません)
```

- シェルの設定(`~/.zshrc` など)に足した `export PATH=".../Sens/bin:$PATH"` の 1 行を消す。
- モデルも消すなら: `~/.cache/huggingface/hub/` の `models--meta-llama--Meta-Llama-3-8B` と `models--EleutherAI--sae-llama-3-8b-32x-v2`。
- 手元版の外にあるものは消えません: 書き出して保存したファイル、Time Machine などのバックアップ、Claude Desktop の設定のフォルダ(`~/Library/Application Support/Claude/`)の `claude_desktop_config.json.sens-backup-*`。`--install` の控えは元の設定(ほかの MCP の server の設定を含む)の写しで、`--remove` の控えは Sens の項目(使えなくなった古い鍵)を含む写しです。要らなければ自分で消してください。

作る人向けの記録(実測・配布物の作り方)は、この配布物には入れていません。

---

<a id="english"></a>

## English

This section covers what you need to install, use and remove the Sens local version. The detailed sections above are in Japanese only.

**Built with Meta Llama 3.** This software makes observations using Meta Llama 3, which you obtain yourself under the Meta Llama 3 Community License. The package does not contain the Llama 3 weights.

**What you need**: a Mac with Apple silicon, macOS 14 or later, 36 GB of memory or more, and 25 GB of free disk space.

**Install**: paste this line into Terminal.

```bash
/bin/bash -c "$(curl -fsSL https://github.com/ecri0/sens-node-lite/releases/latest/download/get-sens.sh)"
```

- It downloads the package and its hash from the Releases of `ecri0/sens-node-lite`, checks them against each other, and runs the installer. If the hash does not match, it stops without installing anything.
- **This version does not carry an Apple signature or notarization.** The hash comes from the same place as the package, so it only shows that nothing was lost or mixed up on the way.
- Before downloading any components, the installer shows the Terms of Service, the Privacy Policy and the AI Notice, and asks whether you agree to them and whether you are 18 or older. If you answer no to either, it stops. Your answer is recorded only on your Mac.
- Messages are in English unless Japanese is the first language in System Settings → General → Language & Region. At the question, type `en` or `ja` to switch. The Japanese documents are the authoritative text.
- To install without the observation components, add `--without-observer` when you run `install.sh` from an unpacked package.

**Get the observation instrument (about 19 GB)**: agree to Meta's license terms at https://huggingface.co/meta-llama/Meta-Llama-3-8B, create a Read token at https://huggingface.co/settings/tokens, then follow the steps on the screen, or run:

```bash
"$HOME/Library/Application Support/Sens/bin/sens" login
"$HOME/Library/Application Support/Sens/bin/sens" models
```

**Open the screen**:

```bash
"$HOME/Library/Application Support/Sens/bin/sens" open
```

The screen is available in English (choose the language on the screen). The messages of `sens export`, `sens import`, `sens migrate`, `sens cli` and `sens mcp` are in Japanese only in this version. To export in English, use the screen: in English, `sens export` stops and tells you so, because its confirmation page is in Japanese only. You can import on the screen too.

**Update**: stop Sens with the line below, then install again.

```bash
"$HOME/Library/Application Support/Sens/bin/sens" stop
```

Your records stay as they are. Nothing checks for updates over the network. A Sphere made with 0.6 stays readable and searchable; new text goes into a new Sphere. 0.7.1 fixes a problem in 0.7.0: after you imported an exported Sphere, you could not name the concepts in its records, and names you had given did not appear. Updating is enough; you do not need to import again. 0.7.2 fixes another problem: in text passed to an AI, My Number, US Social Security numbers, IP addresses and unbroken 15-digit card numbers (starting with 34 or 37) were not masked when they touched Japanese characters, letters or an underscore with no space between them. Updating does not take back anything you have already passed to an AI. It also fixes exports of records you sent to the local version's API: they left out who said each record, how it came in and when it was said. The original Sphere still has these, so export again after updating. Records you added on the screen never had them, so you do not need to export those again.

**Remove**: this deletes the program and all your records, and cannot be undone. Export anything you want to keep first.

```bash
"$HOME/Library/Application Support/Sens/bin/sens" mcp --remove   # only if you connected Claude Desktop
"$HOME/Library/Application Support/Sens/bin/sens" stop
rm -rf "$HOME/Library/Application Support/Sens"
```

The models and your HuggingFace login stay in `~/.cache/huggingface/`. Files you exported, backups such as Time Machine, and copies of the Claude Desktop settings (`~/Library/Application Support/Claude/claude_desktop_config.json.sens-backup-*`) are outside the local version and are not deleted.
