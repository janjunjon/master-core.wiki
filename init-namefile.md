### バイナリ形式データの入力
バイナリデータを入力ファイルとして用いる場合は、GrADSで使われる形式に従ってデータを用意し
ておく必要がある。GrADSのデータ形式は、http://cola.gmu.edu/grads/gadoc/aboutgriddeddata.
html#structure を参照いただきたい。
GrADS 形式データの [PARAM_MKINIT_REAL_(ATMOS|OCEAN|LAND)] の設定例は以下の通りであ
る。


```
&PARAM_MKINIT_REAL_ATMOS
    NUMBER_OF_FILES = 2,
    FILETYPE_ORG = "GrADS",
    BASENAME_ORG = "namelist.grads_boundary.FNL.2005053112-2016051106",
    BASENAME_ADD_NUM = .true.,
    BASENAME_BOUNDARY = ’boundary_d01’,
    BOUNDARY_UPDATE_DT = 21600.0,
    ...
/

&PARAM_MKINIT_REAL_OCEAN
    FILETYPE_ORG = "GrADS",
    BASENAME_ORG = "namelist.grads_boundary.FNL.2005053112-2016051106",
    INTRP_OCEAN_SFC_TEMP = "mask",
    INTRP_OCEAN_TEMP = "mask",
    ...
/

&PARAM_MKINIT_REAL_LAND
    FILETYPE_ORG = "GrADS",
    BASENAME_ORG = "namelist.grads_boundary.FNL.2005053112-2016051106",
    INTRP_LAND_TEMP = "fill",
    INTRP_LAND_WATER = "fill",
    INTRP_LAND_SFC_TEMP = "fill",
/
```
