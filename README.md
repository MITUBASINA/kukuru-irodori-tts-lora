# 戌月ククル LoRA for Irodori-TTS v5-Small

[Irodori-TTS v5-Small](https://huggingface.co/Aratako/Irodori-TTS-v5-Small) を戌月ククルの声に寄せる LoRA です。
参照音声を渡さなくても、戌月ククルの声で読み上げます。

## ダウンロード

ファイルは [Releases](../../releases) にあります。

| ファイル | 大きさ | 用途 |
| --- | --- | --- |
| `kukuru-lora-peft.zip` | 125 MB | LoRA 本体（PEFT 形式）。公式の Irodori-TTS（PyTorch）で使います |
| `Irodori-TTS-v5-Small-Kukuru-LoRA-Q8_0.gguf` | 1.6 GB | LoRA を統合済みのモデル（Q8_0）。[irodori-cpu](https://github.com/nyosegawa/irodori-cpu) でそのまま使えます |
| `kukuru.voice.gguf` | 200 KB | 戌月ククルの参照音声（約 62 秒）から作った声ファイル。速さ優先の v5-Small-MF で使います |

## 使い方

### irodori-cpu（CPU だけで動かす場合）

統合済みモデルで読み上げます。参照音声は要りません。

```
irodori-cpu say Irodori-TTS-v5-Small-Kukuru-LoRA-Q8_0.gguf --voice none --precision int8 --steps 16 --text "こんにちは！" -o out.wav
```

もっと速く読み上げたいときは、v5-Small-MF と声ファイルを組み合わせます（4 ステップ）。

```
irodori-cpu say irodori-tts-v5-mf --voice kukuru.voice.gguf --precision int8 --text "こんにちは！" -o out.wav
```

`[breathy moan]` や `[wet kissing sound]` のような演技・音のタグも使えます。
使えるタグは、Irodori-TTS の [タグ一覧](https://github.com/Aratako/Irodori-TTS/blob/main/docs/tags.csv) にあります。

### 公式 Irodori-TTS（PyTorch）

1. `kukuru-lora-peft.zip` を展開します。
2. 推論のコマンドに `--lora-adapter kukuru-lora-peft` を付けます。

LoRA を元モデルに統合した重みを作るときは、公式リポジトリの `convert_checkpoint_to_safetensors.py` を使います。
`--base-checkpoint` には v5-Small の `model.safetensors` を指定してください。

```
python convert_checkpoint_to_safetensors.py kukuru-lora-peft --base-checkpoint path/to/model.safetensors --output kukuru_merged.safetensors
```

## 学習

| 項目 | 内容 |
| --- | --- |
| 元モデル | Irodori-TTS v5-Small（revision 4d96f8a） |
| 学習データ | 戌月ククルの読み上げ音声 228 本と、フリートーク 13 区間（合計 12.1 分） |
| 学習と評価の分け方 | 学習 222 本、評価 19 本（評価の 19 本は学習に使っていません） |
| LoRA | r=16、alpha=32。DiT 12 層の attention が対象で、長さ予測器（duration predictor）は丸ごと学習 |
| 学習量 | 1500 step（batch 4 × 勾配累積 2）のうち、1250 step の版を公開しています |

## 評価

評価用の 19 文を irodori-cpu（INT8、16 ステップ、参照音声なし）で読み上げて比べました。

- **話者類似度**: WavLM-SV で測り、本物の声の平均にどれだけ近いかを示します。本物の声どうしでは 0.947 です。
- **文字誤り率**: Whisper で書き起こして測ります。漢字とかなの表記の違いも誤りに数えるので、実際の読み間違いより大きめに出ます。

| モデル | 話者類似度 | 文字誤り率 |
| --- | --- | --- |
| LoRA なし | 0.619 | 0.038 |
| 750 step | 0.952 | 0.034 |
| 1000 step | 0.945 | 0.047 |
| **1250 step（公開版）** | **0.956** | 0.056 |
| 1500 step | 0.943 | 0.054 |

## 利用規約

この LoRA と、そこから作った統合済みモデル・声ファイル（以下「本データ」）の利用条件です。

### できること

- 商用利用（動画の収益化、有料の作品・ゲームなど）
- 成人向け（R-18）作品での利用
- 改変（追加学習、量子化、形式の変換など）
- 再配布（改変したものの配布を含む）

### 守ってほしいこと

- 本データで作った音声を公開するときは、「戌月ククル」の名前をクレジットに入れてください。
  - 例: `音声: 戌月ククル（Irodori-TTS LoRA）`
- 本データや改変したものを再配布するときは、この利用規約を同梱するか、このページへのリンクを添えてください。

### 禁止すること

- 法律に反する使い方
- 実在の人物になりすます使い方
- 詐欺など、人をだます目的での使い方
- 生成した音声を、戌月ククル本人の実際の発言だと誤解させる使い方

### 免責

本データは無保証で提供します。本データの利用によって生じた損害について、配布者は責任を負いません。

## ライセンス表記

元モデルなど、本データに含まれる第三者のライセンスは [NOTICE.md](NOTICE.md) にあります。
