# ex15

この練習問題ではRNA-Seqのアライメントファイル(BAM)を、実際にIGVに読み込ませてviewingする。
Case study 2およびIGVの解説のところでも用いた、アラビドプシス(Arabidopsis thaliana)のRNA-seqデータがある。
ライブラリは2D sample (2days dark conditionで生育させた黄色芽生え)と2D2L sample (その後さらに2days light conditionで生育させた緑化芽生え）でそれぞれsampling duplicateを３つについて、Arabidopsis tair10をリファレンスとしてアライメントしたsorted bamファイルを用意してある。

・IGVでの描画にはbamファイルのindexが必要である。samtoolsを使ってindexを作成せよ。

・2D_rep1, 2D_rep2, 2D_rep3, 2D2L_rep1, 2D2L_rep2, 2D2L_rep3のbamファイルをIGVに取り込み描画せよ。
リファレンスとしてデフォルトで登録済みのtair10を選択しておく。
（PCメモリー等のスペックによりメモリー不足、時間がかかる場合は一部データのみで可）

・アラビドプシスのsplice viriant geneとして知られているAT1G02840 geneのlocusを拡大し、sashimi_protを表示させ、splice variantを確認せよ。

## Data

Input reads

(ファイルは、~/data/KY/IGV/ex15　にある)

* condition Dark, rep#1: 2D_rep1.sort.bam
* condition Dark, rep#2: 2D_rep2.sort.bam
* condition Dark, rep#3: 2D_rep3.sort.bam
* condition Light, rep#1: 2D2L_rep1.sort.bam
* condition Light, rep#2: 2D2L_rep2.sort.bam
* condition Light, rep#3: 2D2L_rep3.sort.bam

## Software

* samtools (installed)
* IGV (installed)


## sorted.bamファイルのindex作成

samtools index 2D_rep1.sorted.bam

samtools index 2D_rep2.sorted.bam

samtools index 2D_rep3.sorted.bam

samtools index 2D2L_rep1.sorted.bam

samtools index 2D2L_rep2.sorted.bam

samtools index 2D2L_rep3.sorted.bam

6サンプル実行。

## IGVでの描画

1.PCにIGVをインストールして起動を確認。

2.左上のrefrence指定ボックス右の下矢印をクリックし、More > A.thaliana(TAIR10)を選択

3.File > Load from File ... で作製した.sort.bamを読み込む
適当にズームアップする。

View > PreferencesのalignmetsタブのVisibility range threshold(kb)を上げると広いlocusの描画が可能。

PCのメモリー量や処理速度に応じて増やすと良い

## Sashimi-Plot

Sashimi-Plotを描画してみる。

https://software.broadinstitute.org/software/igv/Sashimi

Sashimi-Plotはゲノム座標とgtf情報に沿ったアライメントデータから、複数のサンプルのスプライスジャンクションを視覚化できる。
サンプルごとのスプライスバリアントの可視化に適する。

ここではsplice variantが知られている、splicing factor SRP34 (AT1G02840)のlocusのSashimi-Plotを見てみる。

tool barのsearch boxにAT1G02840と入力してリターンすると、そのローカスが表示される。

junction trackを右クリックし、ポップアップからSashimi-Plotを選択する。

エキソン連結の数などが表示された結果が得られる。

今回のデータはデータｈ量不足で結果が不明瞭だが、gtf情報にないエキソンが存在していることを伺わせる結果となっている。

