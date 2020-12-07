# NIBB GITC 2020年6月 実践編

基礎生物学研究所 ゲノムインフォマティクス・トレーニングコース 2020年6月 実践編

「RNA-seq解析入門」

[公式HP@基生研](http://www.nibb.ac.jp/gitc/2020-1st/index.html)

## 宿題

受講生の方は以下の宿題を終わらせてトレーニングコースにのぞんで下さい。

* [[宿題|homework]] 

## 日程

* [[program|program]]

### 講義資料

カラー版 PDF

* [RNA-seq 入門 概論 (Overview)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/GITC2006-overview_HO.pdf)
* [NGS 基本フォーマットとツール 復習と補足 (NGS format and tools)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/NGS_advanced.pdf)
    * [回答](https://github.com/nibb-gitc/gitc2020jun-rnaseq/files/4727460/NGS_advanced.pdf)
* [NGS 基本ツール：IGV (NGS basic tools: IGV)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/NGS_IGV.pdf)
* [RNA-seq の解析パイプライン：基礎 (RNA-seq analysis pipeline: Basics)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/GITC200604-RNAseqPLbasic.pdf)
* [RNA-seq：トランスクリプトベース (RNA-seq analysis pipeline: Transcript-based)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/GITC2006-RNAseqTranscriptBased.pdf)
* [RNA-seq：ゲノムベース (RNA-seq analysis pipeline: Genome-based)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/RNA-Seq%20genome%20base.pdf)
* [多変量解析 (Multivariate analysis)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/NIBB_training_course_2020Jul_MS_p-h_v1.pdf)
* [多変量解析(補足資料) (Multivariate analysis (Supplementary material))](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix.key.pdf)
* [RNA-seq：_de novo_ (RNA-seq analysis pipeline: _de novo_)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/GITC2006-RNAseqDeNovo.pdf)
* [Gene Ontology 解析 (Gene Ontology analysis)](https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/GITC2006-Annot_GO.pdf)

講義資料の著作権は基礎生物学研究所に帰属します。無断転載や営利使用を禁止します。引用等のお問い合わせは重信教授まで (shige@nibb.ac.jp)<br> 
The copyright of the lecture materials belongs to the National Institute for Basic Biology, Japan.<br>Unauthorized reproduction or commercial use is prohibited.<br>For inquiries such as quotations, please contact Professor Shigenobu (shige@nibb.ac.jp).

### 練習問題・実戦演習

* [[exercises]]

### サンプルデータ

* [sample_data](https://www.nibb.ac.jp/cproom/gitc/gitc202002.html)




## 参考

### UNIX/R 入門

  * [NIBB GITC 2020年2月 準備編](https://github.com/nibb-unix/gitc202002-unix/wiki)

UNIX 環境の構築に関する資料

  * [Mac UNIX環境構築ガイド](https://github.com/nibb-unix/gitc202002-unix/blob/master/documents/terminal.pdf)
  * [Windows UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2020feb-rnaseq/blob/master/documents/WSL.pdf)

### Web links

NGS Informatics
* [samtools] (http://www.htslib.org)
* [bowtie2] (http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
* [RSEM] (http://deweylab.biostat.wisc.edu/rsem/)
* [eXpress] (http://bio.math.berkeley.edu/eXpress/overview.html)
* [tophat2] (https://ccb.jhu.edu/software/tophat/index.shtml)
* [cufflinks] (http://cole-trapnell-lab.github.io/cufflinks/)
* [bedtools] (https://github.com/arq5x/bedtools2)
* [IGV] (http://www.broadinstitute.org/software/igv/)
* [JBrowse] (http://jbrowse.org/)
* [HISAT2] (https://ccb.jhu.edu/software/hisat2/index.shtml)
* [StringTie] (http://www.ccb.jhu.edu/software/stringtie/)
* [Trinity] (https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* [Salmon] (https://combine-lab.github.io/salmon/)
* [SRAtoolkit] (https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc&f=std)
* [cutadapt] (https://cutadapt.readthedocs.io/en/stable/)

R
* [R home] (http://cran.r-project.org/)
* [R japanese Wiki] (http://www.okadajp.org/RWiki/)
* [Bioconductor] (http://www.bioconductor.org/)
    * [edgeR] (http://www.bioconductor.org/packages/release/bioc/html/edgeR.html)

Programing
* [BioRuby] (http://bioruby.open-bio.org/)
* [BioPerl] (http://bioperl.org)
* [BioPython] (http://biopython.org/wiki/Main_Page)

Gene Ontology
* [Gene Ontology Consortium](http://www.geneontology.org/)

### 参考図書

自習の参考に。

新Ｌｉｎｕｘ／ＵＮＩＸ入門　改訂（ソフトバンククリエイティブ） 林晴比古　[ISBN: 9784797327427]

バイオサイエンスの統計学―正しく活用するための実践理論(南江堂) 市原清志 [ISBN: 978-4-524-22036-6]

Rの基礎とプログラミング技法(丸善出版)  U.リゲス著　石田基広訳  [ISBN: 978-4-621-06131-2]

## FAQ
[[FAQ]]

### Errata

* [[Errata]]

テキストの修正個所が見つかればここに記します。練習問題はwikiを直接修正します。

## その他
[[Tips]]

### オンライン受講のための環境構築

* [[環境構築|setup]] 

* [[接続確認|connection-test]] 

* [[オンラインマニュアル|manual]]

## アンケート

* [コース受講後にアンケートにご協力ください。](https://docs.google.com/forms/d/e/1FAIpQLSddzmA4HcoROldRO9qxmQk4ZQ9QzcYyW9yDPNis64nb0MhYxg/viewform)