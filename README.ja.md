[English](README.md) | [日本語](README.ja.md)

# Gauge Box

iPhone・iPad を、Mac の状態を映す計器盤と、Mac を操作するボタンの盤にするアプリです。

<img src="images/ja-home-iphone.jpg" width="100%" alt="時計・CPU・メモリ・ping・CPU の履歴・ネットワークとディスクの計器">

Gauge Box は、Mac 用の Gauge Box Station と、計器盤を出す側のアプリでひと組です。

| | 入手先 |
| --- | --- |
| **Gauge Box Station**（Mac 用・このリポジトリ）— 設定アプリと、Mac を測ってボタンの動作を実行する常駐部分 | ➡️ [最新版をダウンロード](https://github.com/EVAtiter/GaugeBox-release/releases/latest)（[Homebrew](#homebrew) でも入れられます） |
| **iPhone・iPad 用の Gauge Box** — 計器盤 | [App Store](https://apps.apple.com/app/gauge-box/id6839270591) |
| **Gauge Box Plus** — 複数の Mac のページを、Mac のデスクトップにウインドウで並べる（別のアプリ） | App Store（公開後にリンクを足します） |

iPhone・iPad のアプリにはデモモードがあり、Mac が無くても全部の画面を試せます。

## できること

- **Mac の状態を iPhone・iPad に表示** — CPU（全体・ユーザー・システム）、メモリとスワップ、ディスクの読み書きと空き、ネットワークの受信と送信、ping、熱の状態、バッテリー、稼働時間、GPU の使用率、Neural Engine（ANE）の利用率、消費電力（全体・SoC・SoC 以外・GPU）、CPU と GPU の温度、音量と消音、再生中の曲、負荷の高いプロセス、ボリュームごとの使用量（1.4.0 から）。表示している iPhone・iPad 自身の CPU・メモリ・ストレージ（iPhone・iPad 用の 1.1.0 から）とバッテリー残量（1.4.0 から）も出せます。値は 1 秒ごとに更新します。メモリはアクティビティモニタと同じ数え方です。その Mac で測れない値は「—」と理由を出します。
- **35 種類の計器** — リングと棒のゲージ、数値のタイル、折れ線グラフ、メモリとディスク、コマンドの出力、見出し、デジタル時計とアナログ時計、ボタンとボタンの格子、接続の状態と接続の切替、針のメーター（横針・角型・丸型・丸型 2・2 針の大型）、液体のメーター、ニキシー管の数字とニキシー時計、LED の数字と LED 時計、VU メーター、ドットのグラフ・メーター・ゲージ・数字・時計、システムモニター、プロセス一覧、USB ポートの状況、ボリューム一覧（1.4.0 から）、メディアプレーヤー、音量。同じ場所で計器を順に切り替える Smart Stack と、ページを切り替えるボタンも置けます。
- **計器を自由に並べられる** — Mac の設定アプリのエディターで、12 × 6（iPhone）・12 × 9（iPad・iPhone Duo。iPhone Duo は 1.3.0 から）のマス目に計器を置きます。縦向きの配置を別に作ることもできます。面の形・角の丸み・書体・大きさ・色をページや計器ごとに変えられます。保存する前の中身を、つないでいる端末でそのまま確かめられます（ライブプレビュー）。ページは書き出し・読み込みができ、雛形からも作れます（Tachometer の雛形を同梱）。
- **iPhone・iPad のボタンで Mac を操作** — アプリ・URL・ファイルを開く、シェルのコマンド、ショートカットの実行、キーの組み合わせ、文字の入力、マクロ、ディスプレイを消す、画面のロック、スリープ、音量、曲の操作、AppleScript、順番に実行、トグル（スリープしない・消音・オンとオフで別の動作。今の状態をボタンに出します）、端末のページの切り替え、の 17 種類です。ボタンには SF Symbols か自分の画像を使え、実行の結果を表示します。iPhone・iPad から送るのはボタンの識別子だけで、動作の中身は Mac に置かれます。
- **Mac のデスクトップにウインドウで** — Gauge Box Plus（別のアプリ・App 内課金も別）を入れると、ページごとに枠のないウインドウで開きます。好きな所に置き、大きさを 50〜100% で選び、「常に最前面」や「壁紙に貼り付ける」にできます。次に開いたときも同じ所に戻ります。複数の Mac と同時につなぎ、ウインドウはそれぞれの Mac の値を出します。つなぐ相手の Gauge Box Station は 1.3.0 以降が要り、経路はローカルネットワークだけです。
- **USB と Wi-Fi** — ケーブルを挿していれば USB で、抜けば Wi-Fi で、自動で切り替えてつながります。スリープからの復帰後もつなぎ直します。
- **安全なペアリング** — Mac に出る QR コードを読み取り、両方の画面に出る照合コードを確かめて登録します（USB でつないだ端末は QR なしでもペアリングできます）。通信は暗号化され、ペアリングした端末だけがつながります。
- **複数の Mac を切り替えて** — 1 台の iPhone・iPad を複数の Mac とペアリングし、設定・計器「接続の状態」・ボタンから、表示する Mac を切り替えられます。表示するのは選んだ Mac だけで、レイアウトは Mac ごとに覚えます（iPhone・iPad 用の 1.3.0 から。切り替えて使う Mac には、どれも Gauge Box Station 1.3.0 以降が要ります）。
- **机に置きっぱなしにする前提** — 表示中は画面を自動でロックしません（切れます）。焼き付きを防ぐため表示を少しずつずらし、触らないとき（暗くするまでの時間を選べます）や、Mac とつながっていないとき、夜間は暗くします。暗くしたときの明るさも Gauge Box Station で選べます（1.4.0 から）。しばらく触らないとホームのページへ戻ることもできます。
- **日本語と英語** — システムの言語に合わせます。iPhone・iPad では VoiceOver が計器の名前と値を読み上げます。

## 画面

Tachometer のページ（iPhone）

<img src="images/ja-tacho-iphone.jpg" width="100%" alt="GPU の小さなメーター付きのタコメーター・消費電力と温度の棒・ニキシー管の時計・電力計と燃料計">

ボタンで Mac を操作する（iPhone）

<img src="images/ja-buttons-iphone.jpg" width="100%" alt="Finder・ターミナル・Safari・スクショ・ホームへ・ロックのボタン">

オリジナルの計器（iPad）

<img src="images/ja-instruments-ipad.jpg" width="100%" alt="iPad に並んだタコメーター・針のメーター・VU メーター・ニキシー管の時計・LED の数字・液体のメーター・ドットのグラフと時計">

画面はどれもデモモードで撮ったもので、左上に「デモ」の印が出ています。

## 動作環境

- Mac: macOS 15 Sequoia 以降・Apple Silicon（arm64）専用
- iPhone・iPad: iOS 18・iPadOS 18 以降
- Gauge Box Plus: macOS 15 Sequoia 以降・Apple Silicon（arm64）専用。つなぐ相手は Gauge Box Station 1.3.0 以降

## インストール

### Homebrew

```
brew install --cask EVAtiter/tap/gauge-box
```

> tap が信頼されていないと言われて読み込めないときは、
> 先に `brew trust --cask EVAtiter/tap/gauge-box` を実行してください。

### 手動

1. [Releases](https://github.com/EVAtiter/GaugeBox-release/releases/latest) から `GaugeBoxStation-<バージョン>.zip` をダウンロード
2. 解凍して `Gauge Box Station.app` を `/Applications` へ移す

### アップデート

- **Homebrew**: `brew upgrade --cask gauge-box`
- **手動**: 新しい zip をダウンロードし、`/Applications` の `Gauge Box Station.app` を置き換えます

上げたあと、Gauge Box Station を一度開いてください。通常はエージェントが自動で新しい版に切り替わります。

> **念のため**: まれに、エージェントが新しい版に切り替わらないことがあります。上げる前に「**設定**」のエージェントの欄で「**登録を解除**」を押し、上げたあと新しい Gauge Box Station を開いて「**登録**」を押すと確実です。設定とペアリングは残ります。それでも切り替わらないときは、Mac を再起動してください。

Developer ID で署名し、Apple の公証を受けています。GPU・電力・温度を読む、USB で iPhone・iPad とやり取りする、ボタンの動作を実行するために、App Sandbox を使わずに動きます。

## はじめかた

1. Mac で **Gauge Box Station** を開き、「**設定**」でエージェントを登録します。求められたら、システム設定の「一般」→「ログイン項目」で許可します。エージェントはログイン時に起動し、メニューバーにアイコンは出ません。
2. 「**端末**」で「**端末を追加（QR）**」を押します。
3. iPhone・iPad で Gauge Box を開き、「**Mac とペアリング**」から QR コードを読み取って、照合コードが同じか確かめます。
4. 「**レイアウト**」と「**アクション**」でページとボタンを作ります。保存するとすぐに端末へ反映されます。

### Gauge Box Plus とペアリングするとき

Gauge Box Plus はカメラで QR コードを読めないので、コードを貼り付けます。見たい Mac ごとに 1 回ずつ行います。使っている Mac 自身を見るときは、同じ Mac に Gauge Box Station を入れます。

1. Gauge Box Station の「**端末**」で「**端末を追加（QR）**」を押し、「**コードをコピー**」を押します。
2. Gauge Box Plus の「**設定**」→「**Station**」で、「ペアリング」の欄にコードを貼り付けて「**ペアリング**」を押し、照合コードを Gauge Box Station で確定します。
3. 「**設定**」→「**ページ**」で、出すページにチェックを入れます。ページごとにウインドウが開きます。

### 求められる許可

- **ログイン項目** — エージェントを常駐させるため（登録したときに求められることがあります）
- **アクセシビリティ**（Gauge Box Agent）— 「キーの組み合わせ」「文字を入力」「曲の操作」のボタンを使うときだけ
- **オートメーション** — AppleScript のボタンで他のアプリを操作するとき
- **ローカルネットワーク**（Mac と iPhone・iPad）— Wi-Fi でつなぐため
- **カメラ**（iPhone・iPad）— ペアリングの QR コードを読むため
- **ローカルネットワーク**（Gauge Box Plus）— Gauge Box Station からの接続を受けるため

## アンインストール

- アプリから: 「**設定**」→「**Gauge Box Station をアンインストール…**」で、設定・ペアリングの鍵・許可の記録を消して（自分のページの雛形は残すこともできます）、アプリをゴミ箱へ入れます。
- Homebrew で: `brew uninstall --zap --cask gauge-box` で同じものを消します。

## プライバシー

Gauge Box は個人の情報を集めず、どのサーバーにも何も送りません。Mac がやり取りするのは、ペアリングした iPhone・iPad・Gauge Box Plus とだけで、経路は USB かローカルネットワークです。設定は Mac に置き、ペアリングの鍵はキーチェーンに保存します。

## サポート

- 質問・不具合の報告・要望: [GitHub Discussions](https://github.com/EVAtiter/GaugeBox-release/discussions)

---

Copyright © 2026-2027 EVA Titer. All rights reserved.
