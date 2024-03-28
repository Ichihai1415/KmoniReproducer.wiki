# 使い方(震度データ(独自形式)出力)
更新:2024/03/28 v1.0.0

## 概要
- メインメニュー2で計算したデータを独自形式で出力します。

> [!NOTE]
> - 描画したい際に毎回震度計算する手間を削減できます。

## 形式
JSON形式です。

### フォルダ
名称: `output\shindo\{発生日時:yyyyMMddHHmmss}-{観測点数}-{計算間隔秒数}s-{計算使用秒数}s`

### パラメータファイル
名称: `_param.json`

- `CalStartTime`: (string-DateTime)計算開始日時
- `CalPeriod`: (string-TimeSpan)計算使用時間
- `TotalCalPeriodSec`: (int)計算終了日時-計算開始日時 の秒数
- `HypoLat`: (double)震源緯度
- `HypoLon`: (double)震源経度

#### 例:
```json
{
    "CalStartTime": "2011/03/11 14:46:00",
    "CalPeriod": "00:01:00",
    "TotalCalPeriodSec": 600,
    "HypoLat": 38.103,
    "HypoLon": 142.86
}
```

### 震度データファイル
名称: `{観測点コード/観測点名}.json`

- `StationName`: (string)観測点コード/観測点名
- `StationLat`: (double)観測点緯度
- `StationLon`: (double)観測点経度
- `TimeInt`: (object)日時と震度リスト
> - `(string-DateTime)<IntTime>`: ((string-DateTime),(double))日時と震度のペア

#### 例:
```json
{
    "StationName": "AIC001",
    "StationLat": 35.2974,
    "StationLon": 136.7505,
    "TimeInt": {
        "2000-10-06T13:31:37": 0.1,
        "2000-10-06T13:31:38": 0.7,
        "2000-10-06T13:31:39": 0.7
    }
}
```
