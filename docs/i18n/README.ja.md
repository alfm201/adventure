# ラテールアドベンチャー攻略アシスト | AIによるサイコロ・カードのおすすめ

[한국어](../../README.md) · [English](README.en.md) · **日本語** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

ラテールアドベンチャーで、次にサイコロを振るか、どのカードを使うかを提案するWebアプリです。共有したゲーム画面を読み取る**アシスト**、ゲームの状態を自分で入力する**手動**、選んだサイコロ・カードの結果をアプリ内で再現する**自動**の3つのモードがあります。実際のゲーム操作はプレイヤー自身で行います。

アシストモードの**音声ガイド**は韓国語・英語・日本語・中国語に対応し、女性・男性の声を選べます。音声パックは容量を確認してからダウンロードでき、ブラウザーへの保存や削除も可能です。ガイド音声はGemini 3.8 Flash TTSであらかじめ生成したAI音声です。

## モデルを選ぶ

- **LYRA · v2：** CPUまたはGPUで、ニューラルネットワークと1ステップ探索により行動を評価します。実行デバイスが自動の場合はGPUを優先し、使えないときはCPUに切り替わります。
- **VELA · v5.1：** CPUで先の展開を調べて行動を評価し、接戦ではより深く探索します。v5と同じ価値モデルを使い、探索を改良しました。
- **X36 · G3：** CPUまたはGPUでシミュレーションを繰り返し、選択肢を比較します。

<table>
<thead>
<tr><th nowrap>モデル</th><th nowrap align="right">平均スコア</th><th nowrap>集計方法</th></tr>
</thead>
<tbody>
<tr><td nowrap><b>LYRA · v2</b></td><td nowrap align="right">約1,880.1点</td><td nowrap>補正平均</td></tr>
<tr><td nowrap><b>LYRA · v2</b> 深い探索</td><td nowrap align="right">約1,881.0点</td><td nowrap>補正平均</td></tr>
<tr><td nowrap><b>VELA · v5.1</b></td><td nowrap align="right">約1,881.0点</td><td nowrap>補正平均</td></tr>
<tr><td nowrap><b>X36 · G3</b></td><td nowrap align="right">約1,860.0点</td><td nowrap>単純平均</td></tr>
</tbody>
</table>

- **平均スコア：** それぞれ異なる条件で評価した参考値です。補正平均は、マルチンゲール制御変量（Martingale CV）でサイコロとカードの運による誤差を小さくした推定値です。
- **深い探索：** LYRAで選べる設定で、1回の判断に数秒以上かかることがあります。ほかの記録は初期設定の値です。
- **初回の利用：** モデルファイルはVELAが約**70 MB**、LYRAが約**68 MB**です。公開サイトでブラウザーへの保存に同意すると、次回から保存済みのモデルを使います。
- **推奨メモリの空き：** VELAは約1.5 GB、LYRA（CPU）は約1 GB、LYRA（GPU）はRAM約2 GBとVRAM約500 MBです。LYRAは使用量「普通」の値で、深い探索や「高」ではさらに必要になる場合があります。
- **予想最終スコア：** 選択したモデルのおすすめに最後まで従った場合の予測です。
- **おすすめなしで使う：** モデル選択をキャンセルしてください。

## 自分のPCで起動する

**Node.js 22以降**があれば、追加のパッケージインストールやビルドは不要です。

1. プロジェクトをダウンロードして展開します。
2. 使いたいモデルを以下の**GitHub Releases**からダウンロードし、**解凍せずに**指定の場所へ置きます。X36 · G3だけを使う場合、この手順は不要です。
   - **[VELA v5.1](https://github.com/alfm201/adventure/releases/tag/vela-v5)：** `vela-v5.bin.gz` → `public/models/vela-v5/vela-v5.bin.gz`
   - **[LYRA v2](https://github.com/alfm201/adventure/releases/tag/lyra-v2)：** `lyra-v2.bin.gz` → `public/models/lyra-v2/lyra-v2.bin.gz`
3. プロジェクトフォルダーでターミナルを開き、次のコマンドを実行します。

   ```sh
   node scripts/serve.mjs
   ```

4. ブラウザーで**[http://127.0.0.1:4173/](http://127.0.0.1:4173/)**を開きます。環境変数`PORT`でポート番号を変更することもできます。

`npm start`でも起動できます。利用中はターミナルを開いたままにし、終了するときは`Ctrl+C`を押してください。`index.html`をダブルクリックして直接開く`file://`形式には対応していません。

## モデルのダウンロード・利用

独自のVELA・LYRAモデルは、他のサービスでも自由に利用できます。パッケージに含まれる外部コンポーネントの利用・再配布条件は、[ライセンスと利用許可](../../LICENSING.md)（英語）を確認してください。

モデルファイルは[GitHub Releases](https://github.com/alfm201/adventure/releases)とCloudflareからダウンロードできます。Cloudflareの場合は、以下のアドレスに`GET`リクエストを送信してください。

- **VELA v5.1：** [/models/vela-v5/vela-v5.bin.gz](https://adventure.alfm201.workers.dev/models/vela-v5/vela-v5.bin.gz)
- **LYRA v2：** [/models/lyra-v2/lyra-v2.bin.gz](https://adventure.alfm201.workers.dev/models/lyra-v2/lyra-v2.bin.gz)

LYRAパッケージ内の`LICENSES.txt`には、外部ランタイムのライセンス告知が含まれます。再配布時もこのファイルを保持してください。

単一のサービスから1日あたり数千件以上のモデルダウンロードリクエストが発生する場合は、モデルファイルをご自身のホスティング環境から配信していただけると助かります。

## 使い方・トラブル対応

操作方法やキーボードショートカットは、アプリの**ヘルプ**で確認できます。不具合が起きた場合は、ヘルプの下部にある**診断情報を保存 → ファイル保存**から保存したファイルを、発生時の状況とあわせてお送りください。診断ファイルが自動送信されることはありません。

画像はブラウザーに自動でキャッシュされ、更新時は変更された画像だけを再取得します。画像を編集する場合は、[画像キャッシュの説明](../../src/content/IMAGE_CACHE.md)（韓国語）を参照してください。

## モデルの研究・ビルド

- **[研究概要](../../research/README.md)（英語）：** X36 → VELA → LYRAの流れと評価結果
- **[再現ガイド](../../research/reproduction/README.md)（英語）：** モデルの生成・学習・変換
- **[環境と計算量](../../research/topics/environment.md)（韓国語）：** ゲームの数式モデル（有限資源MDP）、状態空間、探索の分岐数、Oracle実験
- **バージョン別レポート（韓国語）：** VELA [v5.1](../../research/vela-v5.1/report-ko.md) · [v5](../../research/vela-v5/report-ko.md) · [v4.3](../../research/vela-v4.3/report-ko.md) · [v4.2](../../research/vela-v4.2/report-ko.md)、LYRA [v2](../../research/lyra-v2/report-ko.md) · [v1](../../research/lyra-v1/report-ko.md)
- **[ビルド手順](../../src/policies/vela/native/README.md)（韓国語）：** VELAの実行ファイル（WASM）のビルド

[AI プレイ戦略分析レポート（PDF・英語）](../reports/Adventure_AI_Play_Strategy_Analysis_en.pdf)：「AI はなぜこの手を推奨したのか」に実際のプレイ記録の事後分析で答え、その推奨がどこまで信頼できるかを数値で確かめた分析レポートです。

## ライセンス

このリポジトリのコードと文書には[0BSD](../../LICENSE)を適用します。ただし、明示された第三者のコンポーネントや、別途ライセンス・著作権表示のある部分には、それぞれの条件が適用されます。作者のAIモデルと自作画像`81.png`・`82.png`も、クレジット表記や追加の許可なしに、商用利用・改変・再配布できます。Geminiで生成した音声については、作者が保有する権利の範囲で別途利用を許可しています。

その他のゲーム画像と、ゲーム画面から抽出した認識用テンプレートは、これらの許可の対象外です。外部ライブラリを再配布する際は、それぞれのライセンスと告知を保持してください。適用範囲や音声・モデルパッケージの条件については、[ライセンスと利用許可](../../LICENSING.md)（英語）をご確認ください。
