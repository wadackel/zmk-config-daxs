# daxs ZMK設定開発ガイド

daxs のファームウェア。日々のキーマップ変更は [daxial](https://wadackel.github.io/daxial/) で行い、この repo は「daxial が動く土台」と「daxial では変えられないもの」を持つ。構成は [zmk-config-dax6](https://github.com/wadackel/zmk-config-dax6) を移植したもので、判断の経緯は dax6 側の `docs/adr/` にある。

## ビルド手順

ビルドコマンドは `nix develop --command` 経由で実行する。対話型シェルに入る必要はない。

```bash
nix develop --command just setup                  # 初回のみ。west ワークスペースの初期化
nix develop --command just build                  # 全ターゲット
nix develop --command just build-target daxs_R    # daxs_R / daxs_L / settings_reset のどれか
nix develop --command just clean                  # build/ を消す
nix develop --command just pristine               # west ワークスペースごと消す
```

成果物は `build/` に出る:

- `build/daxs_R.uf2` - 右手側（central、トラックボール、ZMK Studio）
- `build/daxs_L.uf2` - 左手側（peripheral、エンコーダー）
- `build/settings_reset.uf2` - 設定リセット用

PR、main への push、手動実行のたびに GitHub Actions（`.github/workflows/build.yml`）が `build.yaml` の 3 ターゲットをビルドする。workflow は upstream の zmkfirmware/zmk のものを SHA で固定しているが、ビルドされる ZMK は `config/west.yml` が指す cormoran の fork。

- `just pristine` は `zephyr/` を丸ごと消すので、git 管理下の `zephyr/module.yml` も消える。実行後は `git checkout zephyr/module.yml` で戻す
- `nix flake update` はしない。新しい nixpkgs は `python310` を持たず、zephyr-nix の評価が darwin で失敗する。Zephyr SDK は 0.17.0 固定（Zephyr 4.1 が想定する版）

## 出荷

変更はブランチを切って PR にし、CI が通ったらマージまで進める。`zmk-dax-modules` の変更も同じで、モジュールの PR を先にマージしてから、この repo の `config/west.yml` をそのコミットの SHA に上げる。設定だけを先にマージすると、CI は新しいオプションを持たない古いモジュールでビルドすることになる

## 書き込み

右手側（central）は daxial の `pnpm flash <uf2>` で、bootloader キーを押さずに書き込める。キーボードが報告する名前と UF2 のファイル名の先頭が一致しないと何も送らない。再起動だけなら `pnpm flash --restart --keyboard daxs`。どちらも、書き込み済みのファームウェアに `dax_system`（`CONFIG_ZMK_DAX_SYSTEM_RPC`）が入っていることが前提で、シリアルポートを他のプログラムが掴んでいないこと。右手側は 1 台でも usbmodem のポートを 2 つ出すので、そのままでは `Expected exactly one usbmodem port` で止まる。Studio に応答する方を `DAXIAL_PORT=<port> pnpm identify` で確かめ、`DAXIAL_PORT` を付けて実行する。左手側は Studio を持たないので、従来どおり bootloader に入れて UF2 をコピーする。

## ディレクトリ構造

- `boards/shields/daxs/` - Shield 定義（dtsi、overlay、conf、Kconfig）
- `config/` - キーマップ（`daxs.keymap`）、ジェスチャーの既定値（`gestures.dtsi`）、`west.yml`
- `module/` - 空の CMakeLists.txt / Kconfig。west が Zephyr を `./zephyr` に取得するため、明示しないとこの repo の Zephyr モジュール定義（`zephyr/module.yml`）が Zephyr 本体の `zephyr/CMakeLists.txt` を拾ってしまう
- `.gitignore` の `zephyr/*` と `!zephyr/module.yml` は組で必要
- dax 系で共有する自作モジュール（マウスジェスチャー、OS レイヤー、ポインターの速さのカーブ、実行時 combo）は [`wadackel/zmk-dax-modules`](https://github.com/wadackel/zmk-dax-modules) にあり、`config/west.yml` から SHA で参照する

## ハードウェア仕様

- 左右分割の 39 キー（L = 20、R = 19）。両側とも Seeed XIAO nRF52840（ボード名 `xiao_ble//zmk`）
- `daxs_R`（右手）が **central**。キーマップ、レイヤー、トラックボール、Studio を担当する
- `daxs_L`（左手）が **peripheral**。keymap に関わる設定は `daxs_R.conf` にだけ書く
- ダイオードは col2row。row は `GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN`、col は `GPIO_ACTIVE_HIGH`
- 設計データは `~/develop/keyboard/daxs`（KiCad）。下の表は PCB の XIAO パッドの net から起こした

### ピン割り当て

| 信号 | ピン | devicetree |
|---|---|---|
| Row0 / Row1 / Row2 / Row3（左右共通） | D1 / D2 / D3 / D6 | `&xiao_d 1` `2` `3` `6` |
| Col0 / Col1 / Col2 / Col3（左右共通） | D10 / D9 / D8 / D7 | `&xiao_d 10` `9` `8` `7` |
| Col4（左右共通） | NFC2 = P0.10 | `&gpio0 10` |
| Col5（L のみ） | NFC1 = P0.09 | `&gpio0 9` |
| エンコーダー A / B（L） | D5 = P0.05 / D0 = P0.02 | `&xiao_d 5` / `&xiao_d 0` |
| トラックボール SCLK / SDIO（R） | P0.05 / P0.04 | `spi0`。MOSI と MISO はどちらも P0.04（3 線式） |
| トラックボール CS / MOTION（R） | P0.09 / P0.02 | `&gpio0 9` / `&gpio0 2` |

- **XIAO の既定のバスは全部無効にしている**（`daxs.dtsi`）。`xiao_serial`（D6 / D7）、`xiao_spi`（D8〜D10）、`xiao_i2c`（D4 / D5）は、どれもマトリクス、エンコーダー、トラックボールのピンと重なる
- **`&uicr { nfct-pins-as-gpios; };` は必須。** P0.09 / P0.10 は NFC ピンで、これが無いと Col4、Col5、トラックボールの CS が動かない
- L の Col0 は外側（小指側）、R の Col0 は内側（人差し指側）

### キー位置

```
 0  1  2  3  4              5  6  7  8  9
10 11 12 13 14         15  16 17 18 19 20
21 22 23 24 25  26     27  28 29 30 31 32
      33 34 35 36      37 38
```

- 15 と 27 は R の内側列（縦 2 個）、26 は L の内側キー、33〜36 は L の親指、37〜38 は R の親指
- **R の内側 2 キーは電気的には Row3 の Col0 / Col1。** 物理位置に合わせて、matrix transform では Row1 と Row2 の行に置いている。R の親指は Row3 の Col2 / Col3
- transform は 4×11 で、R は `col-offset = <6>`
- physical layout（`daxs.dtsi`）は PCB のスイッチ中心座標から作った（17 mm = 100）。daxial はこれだけを見てキーを描く。左右の間隔は任意の値

### ロータリーエンコーダー

L に Alps EC12E が 1 個。`steps = <80>`、`triggers-per-rotation = <40>` は dax6 の値をそのまま置いたもので、daxs の実機では未調整。

- `triggers-per-rotation` は `steps` の整数約数から選ぶ。非整数比だと、休止からの最初の 1 デテントが閾値に届かず空振りする
- スクロールの量は `ZMK_POINTING_DEFAULT_SCRL_VAL`（`daxs.keymap`、既定 120）で調整する。macOS は 60 だと小さすぎて反応しない
- どちらも daxial からは変えられない

### PAW3222 トラックボール

R に SPI0 + MOTION 割り込みで接続する。ドライバーは生の `INPUT_REL_X` / `INPUT_REL_Y` を出すだけで、向きと速さは input-processor のチェーンで決める（`daxs_R.overlay` の `trackball_listener`）。

- **base chain**: `<&tb_pointer>, <&tb_scroll>, <&dax_gestures>`、モードの空きスロット `tb_mode_0`〜`tb_mode_5`、最後に `<&tb_speed>`
  - `tb_pointer` が向きの補正を担う（`trackball_processors.dtsi`）。既定の `xy-swap; x-invert;` は dax6 の値で、daxs のセンサーの向きに合うかは実機で未確認。daxial の Trackball 画面で直せる
  - `tb_scroll` は自分の `layers`（既定は Scroll レイヤー = id 6、`1 << 6`）のどれかが有効な間だけ X/Y をスクロールに変え、向きを反転する。**スクロールするレイヤーは daxial の Trackball 画面（Scroll の Layers）で実行時に変えられる**
  - `dax_gestures` がマウスジェスチャーを判定する（`config/gestures.dtsi`）。`stroke-size` は `stroke-cpi`（1800）での長さで、センサーの解像度に合わせて換算されるので、速さのカーブを変えてもボール上のジェスチャーの大きさは変わらない
  - `tb_speed`（`dax,input-processor-speed`）が速さを決める。ボールの速さ（直近 60 ms）からカーブで、ポインターは CPI、スクロールは 1 インチあたりの刻み数を出す。オンのモードが自分のカーブを持てばそれを、なければベースのカーブを使う。カーブはどれも daxial の Trackball 画面で変えられる（wadackel/daxial#193 の対応以降。Save まで RAM）。チェーンの最後に置く
  - ベースのカーブの既定値は、以前の固定値と同じ平らなカーブ: ポインターは 1800 CPI、スクロールは 28.1 steps/inch（1800 / 64、以前の `tb_scroll` の 1/64）
- **android_override**（Android レイヤー = 1、`process-next` なし）: base chain と同じ処理に、`tb_scroll` が出した WHEEL の反転を足したもの
  - override は base chain より先に走るので、`process-next` で base に渡す形では反転が `tb_scroll` より前になり効かない。そのためチェーン全体を持つ
  - スクロールのレイヤーを listener の override（`layers` はビルド時に固定）で持たないのは、実行時に変えられるようにするため（dax6 の ADR-0016 と同じ）
- センサーの解像度は `tb_speed` が決める: すべてのポインターのカーブの最高点以上で、センサーが取れる最低の値（608〜4826 の 38 刻み）。既定の 1800 では 1824 で読み、1800 に縮める（以前は `res-cpi = <1800>` をドライバーが 38 刻みに切り下げた 1786 で読んでいた）。`res-cpi` は起動して `tb_speed` が設定するまでの値

エンコーダーのスクロールは `trackball_listener` ではなく `&msc_input_listener`（`daxs.keymap` の `android_encoder_override`）を通る。

## スリープ

- 右手側（central）は無操作 5 分で IDLE、1 時間で deep sleep に入る（`daxs_R.conf`）。USB 給電中は deep sleep に入らない（ZMK の仕様）
- IDLE の間は、左右リンクの接続間隔を 7.5 ms から 30 ms に広げる（`zmk-dax-modules` の `CONFIG_ZMK_DAX_SPLIT_IDLE_CONN`）。右手側はこのリンクの central なので接続イベントを間引けず、7.5 ms のままだと何も打っていなくても右手側の待機電流の大半をこのリンクが使う
- 操作が戻ると 7.5 ms に戻す。切り替わるまでの 0.2 秒ほどは左手のキーが最大 30 ms 遅れて届くので、左→右と素早く打つと順番が入れ替わりうる
- 左手側（peripheral）は `CONFIG_ZMK_SLEEP` を切り、`CONFIG_ZMK_DAX_SPLIT_PERIPHERAL_SLEEP` で寝る。右手側とつながっている間は寝ず、接続が切れて 5 分たつと deep sleep に入る（USB 給電中は除く）
  - ZMK 標準の sleep は左手側自身の入力しか数えない。トラックボールだけで使っていると左手側が先に寝て、右手側は左手側を探す scan（60 ms ごとに 30 ms 受信）を続けてしまう
  - 左手側で `CONFIG_ZMK_SLEEP=y` に戻すと、`CONFIG_ZMK_DAX_SPLIT_PERIPHERAL_SLEEP` は依存を満たさず黙って無効になる（Kconfig の warning だけが出る）
- deep sleep から起こせるのはキーだけ（kscan の `wakeup-source`）。両方寝たら左右それぞれでキーを押す。起こすのに押したキーは届かない
- 左手側がいない間（電池切れ、電源オフ）は、右手側が scan し続ける。ZMK の split central の処理なので、この repo とモジュールからは変えられない

## レイヤー構成

| 番号 | 名前 | 説明 |
|---|---|---|
| 0 | Base | デフォルト |
| 1 | Android | BLE プロファイル 3 を選んでいる間、常時アクティブになる上書きレイヤー |
| 2 | Symbol | 記号 |
| 3 | Num | 数字 |
| 4 | Function | ファンクション、矢印、メディア |
| 5 | Mouse | マウスボタン |
| 6 | Scroll | トラックボールがスクロールになる。K+L の combo で入る |
| 7 | Device | BLE 設定、bootloader |
| 8 | MacGesture | macOS 用ジェスチャーの目印（Mouse レイヤーから保持） |
| 9 | Gesture | 通常のジェスチャーの目印（Mouse レイヤーから保持） |
| 10 | reserved_10 | 予約。daxial の「+ New layer」で使う（全キー・エンコーダーとも透過） |
| 11 | reserved_11 | 予約。daxial の「+ New layer」で使う（全キー・エンコーダーとも透過） |
| 12 | reserved_12 | 予約。daxial の「+ New layer」で使う（全キー・エンコーダーとも透過） |
| 13 | reserved_13 | 予約。daxial の「+ New layer」で使う（全キー・エンコーダーとも透過） |
| 14 | reserved_14 | 予約。daxial の「+ New layer」で使う（全キー・エンコーダーとも透過） |
| 15 | reserved_15 | 予約。daxial の「+ New layer」で使う（全キー・エンコーダーとも透過） |

番号は layer id。名前は `display-name`。daxial でレイヤーを追加・削除・並べ替え・複製でき、そのときは予約レイヤーが使われる（Save まで RAM）。

- **keymap にレイヤーを足すときは、`reserved_*` より前に置いて予約を 1 つ消す。** ZMK は有効なレイヤーから順に id を振るので、予約レイヤーより後ろに置いたレイヤーは id がずれる。合計は 16 枚のまま（レイヤー 1 枚はキーごとに binding 1 つ分の RAM と flash を使う）
- **レイヤーは id で数える。** combo の `layers`、ポインターモードの `active-layers`、ジェスチャーの `layers` / `require-layers`、マウスレイヤーはどれも layer id（keymap に書いた順の番号）を指す。daxial でレイヤーを並べ替えても、設定は同じレイヤーについていく
- **全レイヤーに `display-name` を付ける。** 名前のないレイヤーを daxial は位置で「Layer N」と表示するので、並べ替えや削除で別のレイヤーの表示名が変わってしまう

keymap の中でレイヤーの順序を変えると id が変わる。レイヤー番号は次の場所に直書きされているので、keymap で並べ替えるときは全部直す:

- `daxs_R.overlay` の `layers = <6>`（Scroll）と `layers = <1>`（Android）
- `daxs_R.conf` の `CONFIG_ZMK_OS_LAYER_PROFILE_3=1`
- `daxs.keymap` 冒頭の `#define`、`&mo 7` / `&tog 7` / `&lt 5` などの引数、combo の `layers`

Android レイヤーまわりで壊れやすい点:

- **combo の `layers` は `<0 1>` と書く。** combo のレイヤー絞り込みは最上位のアクティブレイヤー 1 つしか見ない
- **Android レイヤーは index 1 に置く。** 上に置くと最上位が常に Android になり、combo のレイヤー限定が効かなくなる
- **レイヤーの出入りは `&tog` / `&mo` で行い、`&to` は使わない。** 常時アクティブな上書きレイヤーを落とす恐れがある（dax6 でも実機未確認）
- **Android レイヤーの `&kp HYPER` は、default_layer の `LEFT_GUI` と同じ位置に置く。** Android では GUI を単独で押すと検索やアシスタントが起動するので、Ctrl+Opt+Shift+Cmd の同時押しにして潰している。HYPER は位置で決まるので、default_layer で GUI を動かしたら HYPER も一緒に動かす

`LCTRL` は左親指の `&mt LEFT_CONTROL LANG2` に、左親指の Shift は隣の `&mt LEFT_SHIFT SPACE` にある。

S は `&ctrl_s`（mod-morph）で、Ctrl を押している間はマクロのスロット 1（`ctrl_s_lang2`）が英数、Ctrl+S の順に送る。日本語入力のままでも tmux の prefix（C-s）の次のキーが IME に入らないようにするため。マクロを `&macro_tap` に書き換えると、各キーを tap-ms のあいだ押し続けるので、prefix の直後に打ったキーが Ctrl+S より先にホストへ届く。

## 実行時設定（daxial）

`daxs_R` を USB でつなぎ、Chromium 系ブラウザで daxial を開く。`CONFIG_ZMK_STUDIO_LOCKING=n` なので unlock 操作は要らない。右手側だけをつないでも usbmodem のポートが 2 つ出て、Studio に応答するのはそのうち 1 つだけ。

| 画面 | 仕組み（custom subsystem の識別子） |
|---|---|
| Keymap（キー割当、レイヤー名） | ZMK Studio の RPC |
| Encoders | `zmk-dax-modules`（`dax_encoder`、値は `dax_settings` 経由） |
| Trackball | `zmk-dax-modules`（向き、モード、速さのカーブは `dax_pointer`。値は `dax_settings` 経由） |
| Gestures | `zmk-dax-modules`（`dax_gesture`） |
| Combos | `zmk-dax-modules`（`dax_combo`） |
| Macros | `zmk-dax-modules`（`dax_macro`） |

daxial から変えられず、この repo に書くもの:

- レイヤーの枚数と順序
- behavior の定義そのもの（`esc_lang2_with_layer` のような独自の hold-tap、mod-morph、tap-dance など）。割り当てられるのはファームウェアが持っている behavior だけ
- hold-tap のタイミング（`tapping-term-ms`、`flavor`、`quick-tap-ms`）、エンコーダーの `triggers-per-rotation`
- input-listener のチェーンの構造、ジェスチャーの組（プロファイル）の個数と名前
- BLE、スリープ、OS レイヤーなどの Kconfig

### 落とし穴

- **keymap / overlay に書いた値は既定値で、アプリで保存した値が優先される。** 既定値を書き換えてフラッシュしても、保存済みの項目には反映されない。戻すにはアプリの reset か `settings_reset.uf2`（BLE のボンドも消える）
- **`dax_enc_*` の `tap-ms` は 16 以上にする**（今は全部 20）。`&msc` の内部周期は 16 ms で、それより短いとスクロールが一切出ない。ビルドエラーにはならない。アプリ側で tap を 16 未満にした場合も同じ
- **`sensor-bindings` を `dax_enc_*`（`dax,behavior-encoder`）以外の behavior にしたレイヤーは、Encoders 画面から編集できない**
- **エンコーダーの割当も Save まで RAM にある。** Discard で戻る。スロットは layer id で数える（並べ替えても割当はその層についていく）
- cormoran の `zmk-behavior-runtime-sensor-rotate` で保存した割当は引き継いでいない。flash に残るが読まれない
- 速さのカーブより前に保存した CPI（`dax_trackball` の `cpi`）とモードの倍率（`scale_mul` / `scale_div`）は引き継いでいない。flash に残るが読まれない（起動ごとに警告ログが出る）
- **マクロのスロットは固定。** 既定値は `slot` で置き場所が決まり、`&esc_lang2_with_layer 4 0` の `0` は `esc_lang2` の `slot`。Macros 画面で名前を変えてもスロットは変わらない。既定値を足すときは空いている番号を `slot` に書く
- **マクロの作成・名前の変更・削除も Save まで RAM にある。** Discard で戻り、保存したことのない既定値も devicetree の内容に戻る。既定値のマクロは削除できず、reset で devicetree の内容に戻す。既定値は起動時に書き込まれず、Studio の通知も出さない
- combo は `runtime_combo_defaults`（`dax,runtime-combo-defaults`）に、マクロは `runtime_macro_defaults`（`dax,runtime-macro-defaults`）に書く。`zmk,combos` と `zmk,behavior-macro` のノードは置かない
- ジェスチャー 1 つにつき behavior は 1 つ。複数の操作はマクロにして割り当てる

## ZMK 本体とモジュール

`config/west.yml` の `zmk` は upstream ではなく `cormoran/zmk` の `main+custom-studio-protocol` を SHA で固定している（ZMK main / Zephyr 4.1 に custom Studio RPC を足したもの）。revision は全モジュールとも dax6 と揃えてあり、daxial が vendoring している proto とも一致する。上げるときは dax6 と daxial も合わせて確かめる。

`zmk-rgbled-widget` の `rgbled_adapter` shield で XIAO 本体の LED に状態を出している（`justfile` の `SHIELD`）。

## 実機で未確認のこと

この repo はビルドと生成された devicetree の確認までで、実機には書き込んでいない。

- 全キーが上の位置番号どおりに反応すること（特に R の内側 2 キーと親指）
- エンコーダーの `steps` / `triggers-per-rotation` が EC12E に合うこと
- トラックボールの向きと速さ（既定のカーブで以前と同じ手触りか、センサーが 1824 CPI になるか）
- スリープまわり（IDLE 中の接続間隔の切り替え、左手側が右手側に合わせて寝ること）
- daxial の各画面が出ること（daxial の repo の `pnpm identify` と `pnpm test:device` で確かめられる。proto の一致は `pnpm check:proto <この repo>`）
