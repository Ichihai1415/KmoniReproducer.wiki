# 使い方(描画)
更新:2024/03/28 v1.0.0

## 概要
- メインメニュー2で計算した/メインメニュー4で読み込んだデータで描画します。

## 描画の設定

- 以下の項目を設定します。
> ### 時間関係
> - 描画開始日時
> - 描画開始日時から終了までの時間
> - 描画間隔
>
> ### 描画詳細関係
> - 観測点円右の観測点名表示
> - 観測点円右の震度表示
> - 自動ズーム(最小震度)
> - 自動ズーム(最大震度との差)
> - 震度階級別色を利用するか
>
> ### マップ関係
> - マップ(画像)サイズ
> - 緯度始点
> - 緯度終点
> - 経度始点
> - 経度終点
> - マップ種類
>
> ### 描画終了後
> - 動画fps

> [!NOTE]
> - 地震データや震度計算に使用したデータで自動入力できるものがあります。
> - 観測点円右の観測点名表示/震度表示は常に拡大表示していないと文字が大量に描画されます。
> - マップの境界線の太さは(({マップサイズ}÷1080)x{マップの種類が都道府県等だったら1、都道府県等+細分区域だったら2,1、都道府県等+細分区域+市町村等だったら3,2,1の順})で固定です。
> - ↑のため、自動ズームで拡大率が変化する場合は11または12にすることを推奨します。
> - 観測点円サイズは(( √(( {マップサイズ}÷{緯度範囲,経度範囲の大きいほう} )÷43.2) )x7)です。
> - 自動ズームは細かな変化を無視しないため描画間隔が短いなどの原因で高頻度で動くことがあります。
> - 自動ズームを設定すると毎回マップを描画するため通常より時間がかかります。
> - 動画作成は[描画について](draw)を参照してください。

## 配色設定
配色設定は`config-color.json`に保存され、読み込まれます。設定ツールはないためメモ帳等で編集してください。

### 形式
JSON ファイルです。(string-Color)形式は`"Alpha,Red,Green,Blue"`です。

- `Map`: (object)地図の配色
  > - `Sea`: (string-Color)海洋の塗りつぶし色
  > - `Japan`: (string-Color)日本の塗りつぶし色
  > - `Japan_Border`: (string-Color)日本の境界線色
- `InfoBack`: (string-Color)右側の塗りつぶし色
- `Text`: (string-Color)テキスト等の色
- `Obs_Border`: (string-Color)観測点円の色(塗りつぶさない)
- `IntColor`: (object)震度の配色
  > - `S0`: (string-Color)震度0の色
  > - `S1`: (string-Color)震度1の色
  > - `S2`: (string-Color)震度2の色
  > - `S3`: (string-Color)震度3の色
  > - `S4`: (string-Color)震度4の色
  > - `S5`: (string-Color)震度5弱の色
  > - `S6`: (string-Color)震度5強の色
  > - `S7`: (string-Color)震度6弱の色
  > - `S8`: (string-Color)震度6強の色
  > - `S9`: (string-Color)震度7の色

#### 例:
```json
{
  "Map": {
    "Sea": "255,30,30,60",
    "Japan": "255,90,90,120",
    "Japan_Border": "127,255,255,255"
  },
  "InfoBack": "255,30,60,90",
  "Text": "255,255,255,255",
  "Obs_Border": "0,127,127,127",
  "IntColor": {
    "S0": "255,80,90,100",
    "S1": "255,60,80,100",
    "S2": "255,45,90,180",
    "S3": "255,50,175,175",
    "S4": "255,240,240,60",
    "S5": "255,250,150,0",
    "S6": "255,250,75,0",
    "S7": "255,200,0,0",
    "S8": "255,100,0,0",
    "S9": "255,100,0,100"
  }
}
```

## 出力
### 形式
画像はPNG形式、設定はJSON形式です。

### 画像
フォルダ:`output\images\{発生日時:yyyyMMddHHmmss}\{発生日時:yyyyMMddHHmmss}-{描画開始(実際の)日時:yyyyMMddHHmmss}`
名称:`{d4}.png` (`0001.png`,`0002.png`,...)

### 設定
フォルダ:`output\images\{発生日時:yyyyMMddHHmmss}\{発生日時:yyyyMMddHHmmss}-{描画開始(実際の)日時:yyyyMMddHHmmss}\config`
名称:

- 色設定:`config_color.json`
- 描画設定:`config_color.json`
- マップ設定:`config_color.json`

#### 色設定
(上記と同じ)

#### 描画設定
- `StartTime`: (string-DateTime)描画開始日時
- `EndTime`: (string-DateTime)描画終了日時
- `DrawSpan`: (string-TimeSpan)描画間隔
- `DrawObsName`: (bool)観測点円右の観測点名表示
- `DrawObsShindo`: (bool)観測点円右の震度表示
- `AutoZoomMin`: (int)自動ズーム(最小震度)
- `AutoZoomMinDif`: (int)自動ズーム(最大震度との差)
- `Obs_UseIntColor`: (bool)震度階級別色を利用するか

##### 例:
```json
{
  "StartTime": "2024-01-01T16:10:00",
  "EndTime": "2024-01-01T16:15:00",
  "DrawSpan": "00:00:00.1000000",
  "DrawObsName": false,
  "DrawObsShindo": false,
  "AutoZoomMin": 3,
  "AutoZoomMinDif": 3,
  "Obs_UseIntColor": true
}
```

#### マップ設定
- `MapSize`: (int)マップのサイズ
- `LatSta`: (double)緯度の始点
- `LatEnd`: (double)緯度の終点
- `LonSta`: (double)経度の始点
- `LonEnd`: (double)経度の終点
- `MapType`: (int)マップの種類(数字)

##### 例
```json
{
    "MapSize": 1080,
    "LatSta": 22.5,
    "LatEnd": 47.5,
    "LonSta": 122.5,
    "LonEnd": 147.5,
    "MapType": 12
}
```
