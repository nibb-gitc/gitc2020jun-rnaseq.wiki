# Preparation　宿題

受講生は、必ず以下の宿題を行なった上で、トレーニングコースにのぞんでください。

宿題を行うにあたって、5月に開催した、**ゲノムインフォマティクス・トレーニングコース 準備編** [「UNIX・R・NGSの基礎」](https://github.com/nibb-unix/gitc201905-unix/wiki)が、参考になるでしょう。

## RNA-seq全般に関する宿題

RNA-seqの主な目的を、2つ挙げなさい。

## UNIXに関する宿題

トレーニングコースでのほとんどの操作はUNIX環境のコマンドラインで行います。UNIXのコマンドライン操作に慣れ、基本的なコマンドは把握しておいて下さい。トレーニングコース準備編のUNIX入門を全て把握する事が理想ではありますが、短期間で完全にマスターする事は困難です。本コース受講に際しては、最低限以下の内容までは把握して臨んでください。

* [UNIX入門（コーステキスト）](https://github.com/nibb-unix/gitc201905-unix/blob/master/documents/1_UNIX.pdf)

1. UNIXの階層型ディレクトリの構造を理解する。（印刷版UNIXコーステキスト p5-11上、PDF版UNIXコーステキスト p8-21上に該当）

2. 次のコマンドに習熟しておく。テキストの該当ページを参照。

ファイル操作系
```
ls, cd, mkdir, pwd, cp
```
テキストデータ処理系
```
less, cat, head, tail, wc, grep
```

## Rに関する宿題

コースではRを使った解析を行います。Rの基本的な操作に慣れておいてください。

習熟度の目安としては、plotによる散布図の作製まで（印刷版Rコーステキスト p59-78上、PDF版Rコーステキスト p1-40上に該当）は最低限マスターしておくこと。

* [R入門（コーステキスト）](https://github.com/nibb-unix/gitc201905-unix/blob/master/documents/3_R.pdf)

## 統計学に関する宿題

1. 検定における帰無仮説の役割は何か？
2. t検定と線形モデルの違いは何か？
3. 多変量解析の第一の目的は高次元データを低次元に圧縮することである。ここで言う低次元の定義は何か？

これら３点について予習し、統計の基礎から線形モデルの導入、多変量解析を学ぶ下地作り、不明な点のあぶり出しを行って本コースに臨んで下さい。

次に、受講生のレベルを把握するために、以下のアンケートご協力お願いします。（テストではありません）。コースの前日までに回答下さい。

* [講義前アンケート(GITC統計学)](https://docs.google.com/forms/d/e/1FAIpQLSfhgwMt5H_pJUB3hCTdB45uPL41fZ4Auz4UY2cdZNw4gKvd7A/viewform)

## NGS基本フォーマット・基本ツールに関する宿題

以下の問題資料中で空欄となっているデータ形式名、およびコマンド行を埋めて完成させて下さい。この資料はコース中に使います。

* [問題資料](https://github.com/nibb-gitc/gitc2019may-rnaseq/blob/master/homework/NGSreview.pdf)

* 参考資料
    + [NGS基本データフォーマット（コーステキスト）](https://github.com/nibb-unix/gitc201905-unix/blob/master/documents/4_NGSformat.pdf)
    + [クオリティコントロールとNGS基本ツール（コーステキスト）](https://github.com/nibb-unix/gitc201905-unix/blob/master/documents/5_qual_tool.pdf)