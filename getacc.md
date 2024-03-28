# 準備(加速度データを取得する)

基本的にはK-NET,KiK-netのほうを推奨します。

## K-NET,KiK-net
[強震観測網のサイト](https://www.kyoshin.bosai.go.jp/kyoshin/)でダウンロードしてください。ユーザ登録していない場合登録が必要です。

## 気象庁
[強震観測データのページ](https://www.data.jma.go.jp/svd/eqev/data/kyoshin/jishin/index.html)でも入手できますが、主な地震のみかつ一括ダウンロードできないため、[長周期地震動の観測結果](https://www.data.jma.go.jp/eew/data/ltpgm_explain/rireki.html)からをお勧めします。
- [約30日以内の最大震度3以上を観測した地震](https://www.data.jma.go.jp/eew/data/ltpgm/eq_list.php)
- [2013/03/28以降に長周期地震動階級1以上を観測した地震](https://www.data.jma.go.jp/eew/data/ltpgm_explain/data/past/past_list.html)

それぞれの詳細ページに**各観測点の加速度ファイル**があるのでそれをダウンロードしてください。なお、2020/02/13 19:33 択捉島南東沖の地震以前のものは.tar.gzなので展開ソフトがない場合適当なフォルダに入れてK-NET,KiK-net読み込みでの.tar.gz展開機能を利用してください。
