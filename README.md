# life_quotes

<img src="docs/screenshot.png" alt="20260804 スクリーンショット" width="480">

名言をランダムに表示するコマンドラインツールを、C・awk・bash・POSIX sh(dash)の4通りで実装し、実行速度を比較したプロジェクト。

## 概要

同一の名言データ(44件、著者・出典付き)を持つ「ランダムに名言をn件表示する」プログラムを、言語・シェルを変えて4通り実装。それぞれをデフォルト設定(10件出力)で50回連続実行し、起動から出力完了までの実行時間を比較した。

比較にあたって得られた知見(POSIX sh版におけるプロセスforkの削減による高速化など)は [NOTES.md](NOTES.md) にまとめている。

## 対象ファイル

| 実装 | ファイル | 実行方法 |
|---|---|---|
| C | `life_quotes.c` | `gcc -O2 -o life_quotes life_quotes.c && ./life_quotes [n]` |
| awk | `life_quotes.awk` | `awk -f life_quotes.awk [n]` |
| bash | `life_quotes.sh` | `./life_quotes.sh [n]` |
| POSIX sh (dash) | `life_quotes_posix.sh` | `./life_quotes_posix.sh [n]` |

引数 `n` は省略時10件。1〜44の範囲で表示件数を指定できる。

## ベンチマーク結果(概要)

50回連続実行(デフォルト10件出力)した際の1回あたり平均実行時間(WSL2環境での計測)。

| 実装 | 平均(1回あたり) |
|---|---|
| C | 1.21ms |
| awk | 2.79ms |
| POSIX sh (改善版) | 3.07ms |
| bash | 4.21ms |

詳細な計測条件・分析・各実装の設計上のポイントは [NOTES.md](NOTES.md) を参照。

## License

MIT License. 詳細は [LICENSE](LICENSE) を参照。
