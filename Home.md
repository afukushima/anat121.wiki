このWikiは[第121回日本解剖学会総会全国学術集会](http://www.procomu.jp/anat121/)のシンポジウムS24「硬組織形成における細胞間相互作用を考える」 (2016年3月30日(水) D会場 14:30-16:20) で、私が発表する「DIYバイオインフォマティクス～細胞間シグナル比較を例として～」の補助資料になります。

福島 敦史

--
以下の手順で遺伝子共発現解析を行いました (Rスクリプト「anat121.R」以下の無いようになっています)。[R](https://cran.r-project.org/)や[Bioconductor](https://www.bioconductor.org/)、[Cytoscape](http://www.cytoscape.org/)などをインストールして実行できます。


(1) キーワード「osteoblast」および「GPL1261」(←Affymetrixのアレイ)でデー タを収集
http://www.ncbi.nlm.nih.gov/gds/?term=GPL1261+osteoblasts

Ratデータなどを除いて、結局使えそうなデータ群は、314アレイサンプル群 (※抄録にある数字より少し増えましたが大筋は変わっておりません) となり、ファイル「target_GSE.txt」にまとめました。


(2) データの品質チェック＆正規化＆データフィルタリング

品質チェック：　今回は省略
正規化：　RMA (http://rmaexpress.bmbolstad.com/)
データフィルタリング：　クロスハイブリが懸念されるprobesetは全て削除 (IDに"s_at", "x_at"がつくもの)


(3) 遺伝子発現パターン間の相関係数をペアワイズで計算

Spearmanの順位相関で計算した後、カットオフ相関係数値 > 0.7なる遺伝子ペアを抽出


(4) 今日送っていただいたターゲットの周りをネットワーク表示

Cytoscape (http://www.cytoscape.org/) というソフトでネットワーク描画ファイル「anat121_rs0.7.cys」を開くことができます。

インストール方法参考ページ：　http://www.iu.a.u-tokyo.ac.jp/install_Cytoscape2014.pdf


注意点：
   一般的にカットオフ相関係数値を下げると (cor.thrの値を変更すればよい)、ネットワークの線（リンクorエッジ）の数は増える。




