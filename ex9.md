# ex9: de novo RNA-seq assembly using Trinity

Trinity でRNA-seq readsをde novo assembling. 実戦演習1 [[case1]] でも使っているシーケンスデータを使って演習する。L1_R1.fastq　と　D1_R1.fastq　のRNA-seq reads をde novo アセンブルする。データの中身の説明については実戦演習２ [[case1]] のwiki pageを参照の事。

## Set up

本練習問題は、bias5のLinux環境で解析する。

### Software

本解析に必要なソフトウェアは以下の通り。bias5にインストール済みである。

* Trinity 

### Data

実戦演習1のイルミナシーケンスデータを使う。MiSeqによる 76-base long の　Single-end データ。
  * ~/data/EX/case1/IlluminaReads/L1_R1.fastq
  * ~/data/EX/case1/IlluminaReads/D1_R1.fastq


### 準備

bias5サーバへ ssh ログインする。

(example)
```
$ ssh course01@bias5.nibb.ac.jp
```
(course01の部分は各自配布されたアカウントに置き換える）。

ex9ディレクトリを新しく作成しその下で解析を行おう。

```sh
$mkdir ex9
$cd ex9
```

Trinityへのパスを通すために、以下のコマンドを一度だけ実行すること。（bias5ではmoduleという仕組みを使ってTrinityのバージョン管理を行っているため。）

```
$ module load Trinityrnaseq/2.10.0
```

正常にロード出来たか、どのバージョンのTrinityが参照されるかを確認しておく。

```
$ Trinity --version
Trinity version: Trinity-v2.10.0
```

### Input readsの準備

扱いやすいよう、L1_R1.fastq　と　D1_R1.fastq　をワーキングディレクトリにコピーもしくはシンボリックリンクしておく。

```bash
$ ln -s ../data/EX/case1/IlluminaReads/L1_R1.fastq
$ ln -s ../data/EX/case1/IlluminaReads/D1_R1.fastq
```

## Run Trinity

```
Trinity --seqType fq --single L1_R1.fastq,D1_R1.fastq --CPU 4 --max_memory 10G > run_trinitity.log 2>&1 &
```

* --CPU, --max_memory は実行するコンピュータの環境によって変更する。--CPUの引数の値を増やせば、計算に使うCPUが増え計算時間は短縮できる。ただし、今回の演習では、多数の受講生が同時に解析するので、決して4以上には増やさない事。ちなみにこの条件で、計算に約1時間かかる。

（共有の大型計算機を使う際は、本来はジョブキューイングシステムを使って計算をするべきである。今回はトレーニングコース用に特別にログインノードで直接実行することを可とする。）

上のコマンドでは、標準出力とエラー出力をまとめて　run_trinitity.log　に保存するように指定している。(> run_trinitity.log 2>&1 の部分)。より詳しく知りたい人は、標準出力、標準エラー、リダイレクトのキーワードでUNIX/Linuxのコマンドラインの基礎の書籍やオンラインリソースを調べて欲しい。一番最後の"&"はバックグラウンドで実行するためのおまじない。

実行中にログファイルの記録を追いかけながら見る為には tail -f を使う。

```
$ tail -f run_trinitity.log
```

Result => trinity_out_dir ディレクトリ以下。"Trinity.fasta" が最終的なアセンブル結果。



## Inspect results

アセンブル結果、"Trinity.fasta"　を検証しよう。

アセンブリの善し悪しを評価する為にはいくつかの指標がある。基本的なものでは、コンティグの数、総塩基数、平均長、N50など。論文では、遺伝子カタログの完全性の検証としてBUSCOなどが使われることが多い。

1) コンティグの数がいくつあるか、UNIXのコマンドラインで調べよう。(hint: grep, wc を使う)。seqkit statsも使える。

```
$ grep "^>" trinity_out_dir/Trinity.fasta |wc
   7413   23636  369525

$ seqkit stats -a trinity_out_dir/Trinity.fasta
file                           format  type  num_seqs    sum_len  min_len  avg_len  max_len   Q1   Q2   Q3  sum_gap  N50  Q20(%)  Q30(%)
trinity_out_dir/Trinity.fasta  FASTA   DNA      7,413  3,088,520      201    416.6    6,372  238  302  473        0  460       0       0
```

contig数7413, N50=460bp であることがわかった。

2) Trinityソフトウェアに含まれる　`TrinityStats.pl` でassembly 諸statisticsを計算。

```
$ /bio/package/Trinityrnaseq/2.4.0/util/TrinityStats.pl Trinity.fasta
```

結果例
```
################################
## Counts of transcripts, etc.
################################
Total trinity 'genes': 	30066
Total trinity transcripts:     	33454
Percent GC: 43.07

########################################
Stats based on ALL transcript contigs:
########################################

       	Contig N10: 2321
       	Contig N20: 1767
       	Contig N30: 1467
       	Contig N40: 1232
       	Contig N50: 1026

       	Median contig length: 482
       	Average contig: 708.33
       	Total assembled bases: 23696544


#####################################################
## Stats based on ONLY LONGEST ISOFORM per 'GENE':
#####################################################

       	Contig N10: 2203
       	Contig N20: 1710
       	Contig N30: 1422
       	Contig N40: 1188
       	Contig N50: 979

       	Median contig length: 453.5
       	Average contig: 676.55
       	Total assembled bases: 20341220
```
