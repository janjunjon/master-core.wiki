## PARAM_MAPPROJECTION (4.2.4 地図投影法と計算領域の位置の設定)

SCALE-RM では、格子点は実距離に基づいて配置される。各格子点での緯度・経度の値は、基準位置の緯度経度を与えることによって、ある地図投影法から計算される。格子の緯度・経度に関する情報は、SCALE が生成する NetCDF 形式の全出力ファイルに含まれる。計算領域の位置と地図投影法は、(PARAM_MAPPROJECTION) で設定できる。この設定は、pp.conf、init.conf、run.confの設定ファイル間で一致させなければならない。上記の設定例を以下に示す。


```
&PARAM_MAPPROJECTION
    MAPPROJECTION_basepoint_lon = 138.727778D0,
    MAPPROJECTION_basepoint_lat = 35.360556D0,
    MAPPROJECTION_type = ’MER’, ; 表 4.2.2 から選択.
/
```


#### SCALE-RM で選択可能な地図投影法
| MPRJ_type | 地図投影法 |
| --- | --- |
| NONE | 地図投影なし（理想実験用)、デフォルト |
| LC | ランベルト正角円錐図法 |
| PS | ポーラーステレオ図法 |
| MER | メルカトル図法 |
| EC | 正距円筒図法 |


(MPRJ_basepoint_lat, MPRJ_basepoint_lon) は、それぞれ基準点の緯度・経度である。デフォルトの設定では、基準点は計算領域の中心である。SCALE-RM では、北緯を正、南緯を負の値として表現し、東経を正、西経を負の値として表現する。経度は 180 度以上の値を用いて表現することができる。上記の設定では、計算領域の中心が北緯 35.360556 度、東経 138.727778 度に設定されている。計算領域の全体は、指定された大きさでこの場所を中心にして配置される。(MAPPROJECTION_type) は地図投影法の種類を表しており、MER はメルカトル図法を意味する。表4.2.2 は、SCALE-RM で現在選択できる地図投影法を示している。メルカトル図法の場合には、投射する円筒に接する基準緯線を (MAPPROJECTION_M_lat) で設定する (単位は度)。一般的に基準緯線は赤道にとることが多い。しかし、メルカトル図法は基準緯線に近いほど歪みが少なく正確であるので、SCALE-RMでは、(MAPPROJECTION_M_lat)を陽に指定しなければ(MAPPROJECTION_basepoint_lat)を基準緯線として用いる。次に、地図投影法の中でも利用頻度が高い、ランベルト正角円錐図法の設定を以下で説明する。以下の例は、現実大気実験チュートリアルで使用した run.d01.conf ファイル内の記述と同じである。


```
&PARAM_MAPPROJECTION
    MAPPROJECTION_basepoint_lon = 135.220404,
    MAPPROJECTION_basepoint_lat = 34.653396,
    MAPPROJECTION_type = ’LC’,
    MAPPROJECTION_LC_lat1 = 30.0,
    MAPPROJECTION_LC_lat2 = 40.0,
\
```