# Spine_preview

https://y-li27.github.io/Spine_preview/

CGSS（シンデレラガールズスターライトステージ）の Spine を再生するウェブツールです。

![ブラウザで［煌めきのひととき］北条加蓮+ を再生しています](images/0954f3e157f6e9bf2f780e4e8fa04869147b9b4e.png)

https://github.com/BA-Momoi/cgss-resource-tool

の spine_preview（v1.8）を元に、ブラウザ上で動かせるようにしたものになります。

## 機能

- スケルトン（.skel / .skel.asset / .skel.bytes / .json）、アトラス、テクスチャを手動で読み込んで再生
- カードの5レイヤー（bg / eff2 / chara / eff1 / fg）とキャラ単体（SPSprachen）に対応
- 背景色、解像度（標準 / 2倍 / 3倍）、再生速度、左右反転の切り替え
- キャンバスのタップ、クリックで全画面表示
- キャラ変更（同じモーションへ別のキャラのアトラスとテクスチャを適用、N / S スケルトンの互換性検査つき）
- MP4 エクスポート（背景色・解像度・30 / 60 / 120fps を選択可能、WebCodecs 対応ブラウザが必要）
- 透明 GIF エクスポート（高さ 240 / 480 / 720px）

cgss-resource-tool 本体のローカルサーバーから開いた場合は、ダウンロード済みリソースの一覧（リソースライブラリ）も表示されます。単体で開いた場合は手動インポートのみになります。

## Copyright
The copyright of CGSS and its related content is held by [BANDAI NAMCO Entertainment Inc.](https://bandainamcoent.co.jp/)  
