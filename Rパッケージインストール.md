1. メニュー「パッケージとデータ」-「パッケージインストーラ」
1. CRAN（バイナリ）または、BioConductor（バイナリ）
1. 検索窓にパッケージ名を入れる
1. 「一覧を取得」
1. パッケージの行を選択
1. 「依存パッケージも含める」にチェック
1. 「選択をインストール」


インストール結果やエラーなどは、Rの画面に出る

* もし下記のエラーが出た場合


```
 警告:   リポジトリー https://cran.ism.ac.jp/bin/macosx/contrib/4.2 に対する索引にアクセスできません :
   URL 'https://cran.ism.ac.jp/bin/macosx/contrib/4.2/PACKAGES' を開けません 
```

リポジトリ cran.ism.ac.jp が死んでいる。リポジトリを変更する

```
> chooseCRANmirror()
```

何を選んでもよいが、おすすめは一番上の「0-Cloud[https]」
