# NGC 4945 IXPE 偏光解析 コマンド手順一覧（完全版）

本ファイルは、NGC 4945（ObsID: `03007199`）の IXPE データ解析において、`xselect` によるスペクトル抽出から応答ファイル生成、XSPEC 同時フィッティング、`ixpepolarization`、および極座標プロット作成までのコマンドの流れを時系列にまとめたものである。

* **作業ディレクトリ**: `/home/dev2/semi/ixpe_data/NGC4945/03007199/event_l2/`
* **CALDB**: `/home/dev2/CALDB`
* **抽出領域**: `src.reg`（中心 `(300.98, 296.58)`, 半径 `0.5 arcmin` / `11.54 pix`）、`bkg.reg`（バックグラウンド領域）
* **重み付け方式**: XSPEC 解析は `NEFF`、`ixpepolarization` は `unweighted`

---

## 全体フロー一覧

| ステップ | フェーズ | 主なコマンド | 目的・出力 |
| :--- | :--- | :--- | :--- |
| **1** | **Stokes $I, Q, U$ スペクトル抽出** | `xselect` (`filter region`, `extract spectrum`) | DU1–3 のソース・バックグラウンド $I, Q, U$ スペクトル（計18個）を抽出 |
| **2** | **応答ファイル（ARF / MRF）生成** | `ixpecalcarf` | 各検出器・抽出領域に対応する ARF（$I$ 用）と MRF（$Q, U$ 用）を生成 |
| **3** | **FITS ヘッダ紐付け** | `fthedit` | ソーススペクトルに `BACKFILE`, `RESPFILE` (RMF), `ANCRFILE` (ARF/MRF) を設定 |
| **4** | **XSPEC 読み込み・同時フィット** | `data`, `ignore`, `statistic`, `model`, `fit` | 3検出器・9スペクトルの 2–8 keV 同時フィッティング |
| **5** | **結果確認・状態保存** | `tclout` / `puts`, `save all` | $\chi^2$, DOF, パラメータ確認・`ngc4945_fit.xcm` 保存 |
| **6** | **誤差評価・2D コンター** | `freeze 2`, `error`, `steppar`, `plot contour` | 上限値評価・$(A, \psi)$ の信頼区間コンター描画 |
| **7** | **モデル非依存偏光計算** | `plist`, `ixpepolarization`, `ftlist` | 2–8 keV の $Q, U$, PD, PA, $\mathrm{MDP}_{99}$ 算出（`QU_allDUs.fits`） |
| **8** | **極座標プロット描画** | `python3 plot_ixpe_qu_polar.py` | 半径＝偏光度・角度＝偏光角の図を出力（`ngc4945_ixpepol_polar.png`） |

---

## ステップ別コマンド詳細

### ステップ 1: `xselect` による Stokes $I, Q, U$ スペクトルの抽出

作業ディレクトリへ移動し、DU1・DU2・DU3 それぞれのイベントファイルから、`NEFF` 重み付けでソースおよびバックグラウンドの Stokes $I, Q, U$ スペクトルを抽出する。

```bash
cd /home/dev2/semi/ixpe_data/NGC4945/03007199/event_l2
ls ixpe03007199_det*_evt2_v02.fits.gz src.reg bkg.reg
```

以下は **DU1** の実行例（**DU2, DU3** についてもファイル名の `det1` を `det2`, `det3` に読み替えて同様に実行する）。

```bash
xselect
```

`xselect` 起動後、対話プロンプトで以下のように入力する。

```text
# セッション名（任意、Enter でも可）
Enter session name > du1

# 1. イベントファイルの読み込み
xsel > read event ixpe03007199_det1_evt2_v02.fits.gz
> Reset the mission? > yes

# 2. ソース領域のフィルタリングと I, Q, U スペクトル抽出 (NEFF 重み付け)
xsel > filter region src.reg
xsel > extract spectrum stokes=NEFF
xsel > save spectrum det1_src
# -> det1_src_I.pha, det1_src_Q.pha, det1_src_U.pha が生成される

# 3. 領域をクリアし、バックグラウンド領域の I, Q, U スペクトルを抽出
xsel > clear region
xsel > filter region bkg.reg
xsel > extract spectrum stokes=NEFF
xsel > save spectrum det1_bkg
# -> det1_bkg_I.pha, det1_bkg_Q.pha, det1_bkg_U.pha が生成される

# 4. xselect を終了
xsel > exit
> Save this session? > no
```

※ 同様に `det2`, `det3` も実行し、計 18 個の `.pha` ファイル（ソース 9 個・バックグラウンド 9 個）を揃える。

---

### ステップ 2: `ixpecalcarf` による ARF / MRF の生成

各検出器のイベントファイルとソース領域 `src.reg` から、`NEFF` 重み付け（`weight=2`）に対応する ARF（Stokes $I$ 用）および MRF（Stokes $Q, U$ 用）を生成する。

```bash
# DU1〜DU3 に対して一括で ARF / MRF を生成
for i in 1 2 3; do
  ixpecalcarf \
    evtfile=ixpe03007199_det${i}_evt2_v02.fits.gz \
    regfile=src.reg \
    weight=2 \
    arfout=det${i}_src.arf \
    mrfout=det${i}_src.mrf \
    clobber=yes
done
```

※ RMF ファイルは CALDB（`/home/dev2/CALDB/data/ixpe/gpd/cpf/rmf/` 配下）の各検出器用ファイルを使用する（`quzcif` 等で該当パスを確認）。

---

### ステップ 3: `fthedit` によるヘッダ紐付け

XSPEC で自動的にバックグラウンドと応答ファイルが読み込まれるよう、各ソーススペクトル（$I, Q, U$）の `SPECTRUM` 拡張ヘッダに `BACKFILE`, `RESPFILE`, `ANCRFILE` を書き込む。

```bash
# RMF パスを変数に設定（例：CALDB 内の各 DU 用 RMF ファイルパスに合わせる）
RMF1="/home/dev2/CALDB/data/ixpe/gpd/cpf/rmf/ixpe_d1_obssim_v012.rmf"
RMF2="/home/dev2/CALDB/data/ixpe/gpd/cpf/rmf/ixpe_d2_obssim_v012.rmf"
RMF3="/home/dev2/CALDB/data/ixpe/gpd/cpf/rmf/ixpe_d3_obssim_v012.rmf"

for i in 1 2 3; do
  eval RMF=\$RMF${i}

  # Stokes I: バックグラウンド + RMF + ARF
  fthedit det${i}_src_I.pha[SPECTRUM] BACKFILE add det${i}_bkg_I.pha
  fthedit det${i}_src_I.pha[SPECTRUM] RESPFILE add ${RMF}
  fthedit det${i}_src_I.pha[SPECTRUM] ANCRFILE add det${i}_src.arf

  # Stokes Q: バックグラウンド + RMF + MRF
  fthedit det${i}_src_Q.pha[SPECTRUM] BACKFILE add det${i}_bkg_Q.pha
  fthedit det${i}_src_Q.pha[SPECTRUM] RESPFILE add ${RMF}
  fthedit det${i}_src_Q.pha[SPECTRUM] ANCRFILE add det${i}_src.mrf

  # Stokes U: バックグラウンド + RMF + MRF
  fthedit det${i}_src_U.pha[SPECTRUM] BACKFILE add det${i}_bkg_U.pha
  fthedit det${i}_src_U.pha[SPECTRUM] RESPFILE add ${RMF}
  fthedit det${i}_src_U.pha[SPECTRUM] ANCRFILE add det${i}_src.mrf
done
```

---

### ステップ 4: XSPEC への読み込み・モデル設定と同時フィッティング

XSPEC を起動し、DU1–3 の計 9 個のスペクトルを 3 つの Data Group として読み込む。

```bash
xspec
```

```tcl
# 1. 3検出器分の I, Q, U スペクトルを Data Group 1〜3 に読み込み
data 1:1 det1_src_I.pha 1:2 det1_src_Q.pha 1:3 det1_src_U.pha
data 2:4 det2_src_I.pha 2:5 det2_src_Q.pha 2:6 det2_src_U.pha
data 3:7 det3_src_I.pha 3:8 det3_src_Q.pha 3:9 det3_src_U.pha

# 2. 解析エネルギー帯域を 2.0-8.0 keV に制限
ignore *:0.0-2.0 8.0-**

# 3. 統計量をカイ二乗に設定
statistic chi

# 4. モデル定義（対話形式で Data Group 1 の初期値を入力、Group 2・3 は Enter でリンク）
#    par1=1.0, par2=0.5, par3=0.05, par4=0.0, par5=2.0, par6=1e-3
model constant*tbabs(polconst*powerlaw)

# 5. 検出器間の規格化定数（constant）を設定
freeze 1
newpar 7 1.0
thaw 7
newpar 13 1.0
thaw 13

# 6. フィッティング実行（継続確認が出た場合は yes、または fit 100）
fit
```

---

### ステップ 5: フィッティング結果の強制表示と保存

`show fit` / `show par` の画面出力が抑制されている環境のため、`tclout` と `puts` で直接結果を表示し、解析状態を保存する。

```tcl
# 統計量・自由度・全18パラメータを表示
tclout stat; puts "Chi-Squared = $xspec_tclout"
tclout dof; puts "DOF = $xspec_tclout"
for {set i 1} {$i <= 18} {incr i} {
  tclout pinfo $i; set name $xspec_tclout
  tclout param $i; set val [lindex $xspec_tclout 0]; set delta [lindex $xspec_tclout 1]
  puts [format "par %2d (%-20s): val = %12.6g  (step = %g)" $i $name $val $delta]
}

# 現在の解析状態を保存
save all ngc4945_fit.xcm
```

---

### ステップ 6: 誤差評価と 2次元コンター（`steppar`）

下限（ほぼ 0）に張り付いて感度のない `nH`（`par 2`）を固定して警告を防ぎつつ、信頼区間と 2次元コンターを計算する。

```tcl
# 1. nH (par 2) を固定して再フィット
freeze 2
fit

# 2. 偏光度 A (par 3) の 1σ, 90%, 99% 信頼区間と 2-8 keV フラックスを取得
error 1.0 3
tclout error 3; puts "A (1 sigma, dChi2=1.0)  : $xspec_tclout"

error 2.706 3
tclout error 3; puts "A (90%,     dChi2=2.706): $xspec_tclout"

error 6.635 3
tclout error 3; puts "A (99%,     dChi2=6.635): $xspec_tclout"

flux 2.0 8.0
tclout flux 1; puts "Flux (2-8 keV): $xspec_tclout"

# 3. 2次元グリッド走査（A vs psi）とコンター描画（50%, 90%, 99%, 99.9% 水準）
steppar 3 0.00 0.40 40 4 -90.0 90.0 36
cpd /xw
tclout stat; plot contour $xspec_tclout 4 1.386 4.61 9.21 13.81

# 4. XSPEC を終了してシェルに戻る
exit
```

---

### ステップ 7: `ixpepolarization` によるモデル非依存偏光計算

シェル上で HEASoft の `ixpepolarization` を実行し、2–8 keV（`pi_lo=50`, `pi_up=200`）の偏光パラメータを直接算出する。

```bash
# 1. ローカル環境の引数形式を確認（infile / pi_up 形式であることを確認）
plist ixpepolarization

# 2. 3検出器分の偏光 FITS（QU_allDUs.fits）と DS9 リージョン（region_QU_allDUs.reg）を生成
ixpepolarization \
  infile="ixpe03007199_det1_evt2_v02.fits.gz,ixpe03007199_det2_evt2_v02.fits.gz,ixpe03007199_det3_evt2_v02.fits.gz" \
  regfile=src.reg \
  outfile=QU_allDUs \
  t_lo=- t_up=- \
  pi_lo=50 pi_up=200 \
  weight_scheme=unweighted \
  clobber=yes

# 3. 算出されたテーブル（DU1, DU2, DU3, Combined）の数値を確認
ftlist QU_allDUs.fits T
```

---

### ステップ 8: 極座標プロット（半径＝偏光度、角度＝偏光角）の描画

公式ツール `ixpeplot_polarization` を確認したのち、HEASoft 6.37.1 の `KeyError: 4` バグを回避するため Python スクリプトで描画する。

```bash
# （参考）公式ツールの確認・実行（4テーブル読み込み時に KeyError: 4 が発生）
plist ixpeplot_polarization
ixpeplot_polarization infile=QU_allDUs.fits

# 代替として Python スクリプトを実行し、ngc4945_ixpepol_polar.png を生成
python3 plot_ixpe_qu_polar.py
```