# Wiki
更新:2024/03/28 v1.0.0

> [!CAUTION]
> - .NET8ランタイムが必要です。
> - あまりエラー対策をしていない+デバッグしていない+データの形式が変わることがある等によりエラーとなることがあります。

右のLinksから各ページを確認してください。

## サンプル動画
画像をクリックするとYouTubeの再生ページが開きます。

### 令和6年能登半島地震
K-NET,KiK-net
[![](images/thumbnails/t-UMK2v8nBE.png)](https://www.youtube.com/watch?v=t-UMK2v8nBE)
config_draw.json:
```json
{"StartTime":"2024-01-01T16:10:00","EndTime":"2024-01-01T16:15:00","DrawSpan":"00:00:00.1000000","ObsSize":7,"DrawObsName":false,"DrawObsShindo":false,"AutoZoomMin":3,"AutoZoomMinDif":3,"Obs_UseIntColor":true}
```

### 平成28年熊本地震(比較)
K-NET,KiK-net,気象庁
[![](images/thumbnails/WBVhc5jRlUg.jpg)](https://www.youtube.com/watch?v=WBVhc5jRlUg)
config_draw.json:<br>
左上:
```json
{"StartTime":"2016-04-14T21:26:34.4","EndTime":"2016-04-14T21:32:34.4","DrawSpan":"00:00:00.1000000","DrawObsName":false,"DrawObsShindo":false,"AutoZoomMin":3,"AutoZoomMinDif":3,"Obs_UseIntColor":true}
```
左下:
```json
{"StartTime":"2016-04-14T21:26:34.4","EndTime":"2016-04-14T21:32:34.4","DrawSpan":"00:00:00.1000000","DrawObsName":false,"DrawObsShindo":false,"AutoZoomMin":1,"AutoZoomMinDif":4,"Obs_UseIntColor":false}
```
右上:
```json
{"StartTime":"2016-04-16T01:25:05.4","EndTime":"2016-04-16T01:31:05.4","DrawSpan":"00:00:00.1000000","DrawObsName":false,"DrawObsShindo":false,"AutoZoomMin":3,"AutoZoomMinDif":3,"Obs_UseIntColor":true}
```
右下:
```json
{"StartTime":"2016-04-16T01:25:05.4","EndTime":"2016-04-16T01:31:05.4","DrawSpan":"00:00:00.1000000","DrawObsName":false,"DrawObsShindo":false,"AutoZoomMin":1,"AutoZoomMinDif":4,"Obs_UseIntColor":false}
```
