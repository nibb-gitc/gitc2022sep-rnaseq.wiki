# オンライン受講のための環境構築

今回のトレーニングコースはオンラインでの開催となります。受講生の皆さんは、以下ガイドにしたがって、事前にお手持ちのコンピュータで環境を構築しておいてください。


## 受講時に主に使う配信・質問対応ツール
* オンラインレクチャー・サポートのためのソフトウェアをお手持ちの端末にインストールしてください。
  * Zoom　
    * https://zoom.us/
    * 講義はZoomで配信されます。
    * クライアント版を推奨いたします。
    * インストール・利用方法は[こちら](https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/documents/Zoom_setup.pdf)
    * **可能な限りアップデートを行っていただき、バージョン5.7以上での利用をお願いします。**

  * Slack (受講生のみ)
    * https://slack.com/intl/ja-jp/
    * 講義中でのマシントラブル、個別の質問などの対応に使用します。
    * PCやスマートフォンで利用可能です。
    * PCでご利用の場合はクライアント版を推奨いたします。
    * インストール・利用方法は[こちら](https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/documents/slack_setup.pdf)
    * インストール方法やワークスペース等、詳細につきましては受講生の皆様にメールでご連絡いたします。

## 講義内で使用する解析用ソフトウェア
* コースで使う解析ソフトウェアをお手持ちの端末にインストールしてください。
  * IGV 
    * http://software.broadinstitute.org/software/igv/
    * Download IGV → OSに合った「Java included」を選択してインストール
      * M1 プロセッサ Mac には、Java included はインストールできない。Javaを別にインストールし、「Separate Java 11 required」を選択すること
  * R　
    * https://www.r-project.org/
      * 以下、追加で必要なパッケージ（依存パッケージを含む）（[インストールで困ったら](https://github.com/nibb-gitc/gitc2022sep-rnaseq/wiki/R%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)）
      * CRAN パッケージ：
        * coop
        * dendextend
        * gplots
        * ggnewscale
        * ggridges
        * ggupset
        * rgl （インストールが失敗する場合は先に、Xquartz https://www.xquartz.org/ をインストールする（Mac））
        * Rtsne
        * umap<br>
      * Bioconductor パッケージ (https://bioconductor.org/install/ を参照)：
        * edgeR
        * topGO
        * Rgraphviz
        * org.Mm.eg.db
        * org.Sc.sgd.db
        * AnnotationHub
        * clusterProfiler<br>


  * 表計算ソフトウェア（必須ではありません）
    * データの閲覧にのみ使用します。
    * Excel, OpenOffice Calc, Numbers など何を使用しても構いません。

## リモートログイン・シェル環境の構築 （受講生のみ）
* コースの実習では、基礎生物学研究所内の大型計算サーバ「生物情報解析システム」にログインしてUNIXを実行します。そのための環境をお手持ちの端末に準備ください。
  * VPN接続（Mac, Windows どちらも必須）
    * 基礎生物学研究所内の計算サーバにログインする前に、まず「VPN接続」と呼ばれる特別な接続を基礎生物学研究所に対して実行する必要があります。詳細につきましては受講生の皆様にメールでご連絡いたします。
  * MacOS
    * OS標準の"ターミナル.app"を使用します。以下の[ドキュメント](https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/documents/terminal.pdf) を参考にして、Command Line Tools のインストールまでを終えておいて下さい。

  * Windows10
    * Windows Subsystem for Linux および Windows Terminal を使用します。以下の[ドキュメント](https://github.com/nibb-gitc/gitc2022sep-rnaseq/blob/main/documents/WSL.pdf)を参考にして、Windows Terminal までのインストールを終えておいて下さい。

## デュアルディスプレイの推奨
* 本講習は一般的なノートPCでも受講いただけますが、下記の環境であるとより一層受講しやすくなります。
  * デュアルディスプレイ(講義画面(Zoom)と演習画面(演習環境及び質問対応ツールのSlack)を分離するため)
  * 安定したネット通信ができる環境(例: 有線LAN接続)
