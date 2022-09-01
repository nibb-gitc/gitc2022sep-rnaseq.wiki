# NIBB GITC 2022 夏 RNA-seq入門

基礎生物学研究所 ゲノムインフォマティクス・トレーニングコース 2022年9月 RNA-seq入門

「RNA-seq入門 ： RNA-seq解析パイプライン」

[公式HP@NIBB](https://www.nibb.ac.jp/gitc/2022-1st/)

## オンライン受講のための環境構築について

* [[受講環境の構築|support]] 

## 宿題

受講生の方は以下の宿題を終わらせてトレーニングコースにのぞんで下さい。

* [[宿題|homework]] 

## 日程

* [[program|program]]

## 講義資料

カラー版PDF(正常に表示されない場合はダウンロードしてご覧ください)

* 0. [[Introduction|https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/0_GITC2208-overview.pdf]]
* 1. [[NGS 基本フォーマットとツール (NGS Basic Formats and Tools, reviewing the last lecture + supplement)|https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/1_NGS_advanced_202208.pdf]]
* 2. [[NGS 基本ツール：IGV (NGS basic tools: IGV)|https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/2_NGS%E5%8F%AF%E8%A6%96%E5%8C%96%E3%83%84%E3%83%BC%E3%83%ABIGV.pdf]]
* 3. [[RNA-seq の解析パイプライン：基礎 (RNA-seq analysis pipeline: Basics)|https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/3_GITC2208-RNAseqPLbasic_SS_220821a_HO.pdf]]
* 4. [[RNA-seq：トランスクリプトベース (RNA-seq analysis pipeline: Transcript-based)|https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/4_GITC2208-RNAseqTranscriptBased_SS_220821a_HO.pdf]]
* 5. [[RNA-seq：ゲノムベース (RNA-seq analysis pipeline: Genome-based)|https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/5_RNA-Seq%20genome%20base.pdf]]
* 6. [RNA-seq：_de novo_ & single cell (RNA-seq analysis pipeline: _de novo_)](https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/6_GITC2208-RNAseqDeNovo_SS_220821a.pdf)
* 7. [[多変量解析 (Multivariate analysis)|https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/7_NIBB_training_course_2022Sep_MS_p-h_v1.pdf]]
   * 補足資料 [[線形モデル・計画行列 (Linear model / Design matrix)|https://github.com/nibb-gitc/gitc2020jun-rnaseq/blob/master/textbook/NIBB_training_course_2020Jul_MS1_v0_design-contrast_matrix.key.pdf]]
* 8. [[Gene Ontology 解析|https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/textbook/8_GOanalysis.pdf]]

講義資料の著作権は基礎生物学研究所に帰属します。無断転載や営利使用を禁止します。引用等のお問い合わせは重信教授まで (shige@nibb.ac.jp)<br> 
The copyright of the lecture materials belongs to the National Institute for Basic Biology, Japan.<br>Unauthorized reproduction or commercial use is prohibited.<br>For inquiries such as quotations, please contact Professor Shigenobu (shige@nibb.ac.jp).

### 練習問題・実戦演習

* [[Exercise]]

### サンプルデータ

* [[sample_data|https://www.nibb.ac.jp/cproom/gitc/gitc202208.html]]

## 参考

### NGS解析入門

  * [NIBB GITC 2022年02月 NGS解析入門](https://github.com/nibb-unix/gitc202202-unix/wiki)

UNIX 環境の構築に関する資料

  * [Mac UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/documents/terminal.pdf)
  * [Windows UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/documents/WSL.pdf)

### Web links

NGS Informatics
* [samtools] (http://www.htslib.org)
* [bowtie2] (http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
* [RSEM] (http://deweylab.biostat.wisc.edu/rsem/)
* [bedtools] (https://github.com/arq5x/bedtools2)
* [IGV] (http://www.broadinstitute.org/software/igv/)
* [JBrowse] (http://jbrowse.org/)
* [HISAT2] (https://ccb.jhu.edu/software/hisat2/index.shtml)
* [StringTie] (http://www.ccb.jhu.edu/software/stringtie/)
* [Trinity] (https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* [Salmon] (https://combine-lab.github.io/salmon/)
* [SRAtoolkit] (https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc&f=std)
* [cutadapt] (https://cutadapt.readthedocs.io/en/stable/)
* [seqkit] (https://bioinf.shenwei.me/seqkit/)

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

NGS Informatics (Obsolete)

* [eXpress] (http://bio.math.berkeley.edu/eXpress/overview.html)
* [tophat2] (https://ccb.jhu.edu/software/tophat/index.shtml)
* [cufflinks] (http://cole-trapnell-lab.github.io/cufflinks/)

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

## アンケート
トレーニングコース終了後、アンケートにご協力ください
* [受講生](https://forms.gle/knbbmEt66P5Rg6SG8)
* [聴講生](https://forms.gle/ExMUfF1w1SUusqRTA)