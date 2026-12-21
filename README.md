# michivol-maps

[交差点ボリュームガード (みちボリューム)](https://github.com/hushhat/michivol) がダウンロードして使う、日本全国の道路の地図データ。

## 中身
- `index.json` … マスの一覧 (マスごとの大きさと SHA-256)、都道府県ごとのマスの一覧、データの日付
- `<i>_<j>.rvgm.gz` … 0.5 度四方のマスの道路データ (gzip)。i = floor(緯度 / 0.5)、j = floor(経度 / 0.5)。
  例: いわき駅 (北緯 37.06°, 東経 140.89°) は `74_281.rvgm.gz`
- 日本の都道府県の陸地に 0.01 度の余裕をつけて覆う 326 マス (北方領土と沖ノ鳥島は含まない)。1 マスは南北約 55km・東西約 40〜50km

形式 (RVGM version 2) と作り方は、アプリのリポジトリの `app/src/main/java/com/example/roadvolumeguard/OfflineMap.kt` と
`tools/build_japan_maps.py` を参照。

## 出典・ライセンス
道路データ © OpenStreetMap contributors。
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/) で提供されている。
このリポジトリの地図データも ODbL 1.0 に従う (OpenStreetMap から作った派生データベース)。

Overture Maps Foundation の transportation テーマ (リリース 2026-12-16.0、OpenStreetMap 2026-12-05 時点のデータ) から、
道路の中心線・交差点・横断歩道だけを取り出して作成した。
横断歩道は、Overture のデータに入っていない点で描かれたもの (`highway=crossing`) を、OpenStreetMap (Overpass API、2026-12-21 時点) から足した
(`tools/add_crosswalks.py`。すでにある横断歩道から 3m 以内のものは除く)。全国で約 64 万か所。

地図には誤りや古い情報が含まれることがある。道路を渡るときの安全確認は必ず自分で行うこと。
