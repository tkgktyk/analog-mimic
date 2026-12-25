# hardware/assembly

基板の版ごとの製造データと図。フォルダ名は版の日付(`mimic01_YYYYMMDD/`)。

- `mimic01.zip`(ガーバーとドリル)、`bom.csv`、`positions.csv`、`designators.csv`、`netlist.ipc`:KiCadのFabrication Toolkitで出したJLCPCB向けの製造データ(`hardware/mimic0x/mimic01/production/`からコピー)
- `mimic01_pcb.png`:KiCadの3Dビューアで撮った基板の画像(背景は緑)
- `mimic01.png`:`mimic01_pcb.png`を加工した画像(緑を透明にして切り抜き、半分に縮小、黒の背景と枠)
- `mimic01.svg`:`mimic01.png`にピンのラベルを重ねた図(READMEに載せる)
- `pinout_diagram.py`、`mimic01.csv`:ピン配置の図の元

## ピン配置の図の作り方

### 1. KiCadの3Dビューアで基板の画像を撮る

3Dビューアで**mimic**を選ぶ。視点(ビューポート)は`mimic01.kicad_pro`に、色はプリセットとしてKiCadの設定に、どちらもmimicという名前で保存してある。色のプリセットはリポジトリに入っていないので、別のPCでは下の表のとおりに設定する。

3Dビューアの色の設定(環境設定 → 3Dビューア → 色)は次のとおり。

| 項目 | 色 |
|---|---|
| 背景(上・下とも) | `#00FF00` |
| ソルダーレジスト(F.Mask、B.Mask) | `#FFFFFFD4`(白、少し透ける) |
| シルク(F.SilkS、B.SilkS) | `#000000` |

- 背景は必ず`#00FF00`にする。`gen_transparent_png.py`はこの色(各色の差10以内)だけを透明にする。
- 投影は**正投影**、視点は真上(上面)。
- 3Dビューアのエクスポート機能(PNG)で、版のフォルダに`mimic01_pcb.png`として保存する。
- 画像の大きさはウィンドウの大きさと拡大率で決まる。`mimic01_20261029`は2144 × 1220 pxで書き出し、`mimic01.png`は588 × 331 px(ピンの間隔42 px)。大きさが変わると、`pinout_diagram.py`のピンの座標がずれる。

### 2. 加工と図の作成(版のフォルダで)

```
python ..\gen_transparent_png.py mimic01_pcb.png mimic01.png
py -m pinout.manager --overwrite --export pinout_diagram.py mimic01.svg
```

- `pinout_diagram.py`のピンの座標(`left_start`、`right_start`、`bottom_start`、`pin_pitch_v`、`pin_pitch_h`)は`mimic01.png`上の画素の座標。画像の大きさが変わったら測り直す。
- `pinout`パッケージが要る(`pip install pinout`)。スタイルは`../pinout_styles.css`。
