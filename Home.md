README

Atsushi Fukushima
--
以下の手順で遺伝子共発現解析を行いました。


(1) キーワード「osteoblast」および「GPL1261」(←Affymetrixのアレイ)でデー タを収集
http://www.ncbi.nlm.nih.gov/gds/?term=GPL1261+osteoblasts

Ratデータなどを除いて、結局使えそうなデータ群は、313アレイサンプル群となり、ファイル
「target_GSE.txt」にまとめました。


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




