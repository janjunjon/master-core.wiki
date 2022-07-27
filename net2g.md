## Netcdf2grads (net2g)
net2g には 2 つの役割があり、[i] ノード毎に分割されたヒストリファイル (history.***.nc）を結合し、[ii] GrADS で読み込めるバイナリ形式に変換することを行う。net2g は MPI 並列プログラムとしても実行できる。その他、net2g の機能として以下が利用できる。
- モデル面から任意の高度面や圧力面へのデータ内挿
- 3 次元変数に対する鉛直カラム中の平均値・最大値・最小値、鉛直積算値の出力
- 3 次元変数を鉛直層ごとに分割したファイルとして出力
- 時間ステップごとに分割したファイルとして出力
- net2g に使用する MPI プロセス数は、SCALE-RM 実行時の MPI プロセス数の約数でなけれ
ばならない。
- [PARAM_FILE_HISTORY_CARTESC]の(FILE_HISTORY_CARTESC_BOUNDARY)を.false. に設定
して、SCALE-RM のヒストリファイルを出力する必要がある。
- 2 次元データと 3 次元データは同時に変換できない。
- 変換できるデータは history データのみである。


## 設定ファイル例：3 次元変数の変換
```
&LOGOUT
    LOG_BASENAME = "LOG_d01_3d",
    LOG_ALL_OUTPUT = .false.,
/

&INFO
    TIME_STARTDATE = 2000, 1, 1, 0, 0, 0,
    START_TSTEP = 1,
    END_TSTEP = 25,
    DOMAIN_NUM = 1,
    CONFFILE = "../run/run.d01.conf",
    IDIR = "../run",
    Z_LEV_TYPE = "plev",
    MAPPROJ_ctl = .true.
/

&VARI
    VNAME = "PT","U","V","W","QHYD",
    TARGET_ZLEV = 850,500,200,
/
```

### [LOGOUT]（このネームリストは必須ではない）
- (LOG_BASENAME)：デフォルトの LOG ファイル名「LOG」を変更したいときに指定する。
- (LOG_ALL_OUTPUT)：0 番以外のプロセスも LOG ファイルに出力させたい場合に、“true”にする。デフォルト値は “false” である。

### [INFO]
- (TIME_STARTDATE)：変換する NetCDF データの最初の日時を指定。
- (START_TSTEP)：変換する NetCDF データの最初の時間ステップを指定する。最初のいくつかのステップを飛ばしたい場合に適切な値を指定する。デフォルト値は 1 である。
- (END_TSTEP)：変換する NetCDF データの最後の時間ステップを指定する。必ず指定すること。
- (DOMAIN_NUM)：ドメイン番号を指定する。デフォルト値は 1 である。
- (CONFFILE)：SCALE-RM 実行時のrun.***.confのパスを指定する（ファイル名を含む）。
- (IDIR)：SCALE-RM のヒストリファイルのパスを指定する。
- (Z_LEV_TYPE)：鉛直方向のデータ変換の種類を指定する。"original"はモデル面を表す。"plev"は気圧面、"zlev"は高度面に内挿して出力する。"anal"を指定すると簡易解
析を行なった結果を出力する（詳細は後ほど説明）。デフォルト値は"plev"である。
- (MAPPROJ_ctl)：pdef を使った投影図法に対応した「ctl」ファイルを出力するかどうか。
現在は、ランベルト図法にのみ対応。

### [VARI]
- (VNAME)：変換したい変数の名前を指定。デフォルトでは、"PT","PRES","U","V", "W","QHYD"が指定される。
- (TARGET_ZLEV)：(Z_LEV_TYPE) に応じた変換高度を指定。"plev"の場合の単位は [hPa]、"zlev"の場合の単位は [m] である。また、"original"の場合には格子点番号で指定する。デフォルトでは、14 層 (1000hPa、975hPa、950hPa、925hPa、900hPa、850hPa、800hPa、700hPa、600hPa、500hPa、400hPa、300hPa、250hPa、200 hPa) が指定される。
