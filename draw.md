# 描画について
更新:2024/03/28 v1.0.0

> [!NOTE]
> 画像描画については[使い方(描画)](usage_5.md)を参照してください。
- 地図データは気象庁の[予報区等GISデータの一覧](https://www.data.jma.go.jp/developer/gis.html)のシェープファイル形式のGISデータを、[mapshaper](https://mapshaper.org/)で簡素化し、GeoJSONに変換したものです。簡素化率は、軽量が0.1%、詳細が1%です。
- フォントは[Koruri Regular](https://koruri.github.io/)を利用しています(リソース埋め込み、実行時コピー)。

## 動画
- 描画後に動画作成案内(fps入力)が出ます。ffmpeg.exeのパスが通っていればfpsを入力すれば自動で動画(mp4)を作成します。
- フォルダは画像と同じ、ファイル名は`_output_{fps}.mp4`です。
- 動画作成案内を閉じても`_makevideo.bat`を使うことで簡単に動画が作成できます。画像があるフォルダにコピーし、実行してfps(フレームレート)を入力してください。
