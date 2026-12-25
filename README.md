# Analog Mimic(analog-mimic)

[English](README.en.md)

<a href="hardware/assembly/mimic01_20260522/mimic01_photo.jpg">
  <img src="hardware/assembly/mimic01_20260522/mimic01_photo.jpg" alt="Analog Mimic 01" width="400">
</a>

<a href="https://certification.oshwa.org/jp000025.html">
  <img src="docs/oshw/certification-mark-JP000025-stacked.svg" alt="OSHWA 認証オープンソースハードウェア JP000025" height="100">
  <img src="docs/oshw/oshw_facts.svg" alt="ライセンス:ハードウェア CERN-OHL-S-2.0、ソフトウェア GPL-3.0-only、ドキュメント CC-BY-4.0" height="100">
</a>

## 概要

Analog Mimic はプログラムで中身を入れかえられるアナログ回路のモジュールです。マイコンと DSP で、増幅器やフィルタ、比較器などのアナログ回路の動きを、本物の電圧の入出力のまま再現します。

- **いろいろな回路になる**:増幅器、フィルタ、積分器、比較器、整流回路、発振器、変調器、対数アンプなど(下の「[できること](#できること)」)。
- **すぐに切りかわる**:I²C の命令 1 つで、回路の種類も定数も、動かしたまま変えられます。
- **そのままつなげる**:ブレッドボードやいつもの試作の回路に、部品の 1 つとして組みこめます。

[![Analog Mimic のコンセプト(クリックで紹介動画)](docs/images/mimic_concept_play.svg)](https://youtube.com/shorts/RLOtyyoCFZA)

画像をクリックすると、1 枚の基板がいろいろな回路に切りかわる様子をショート動画(54 秒)で見られます。

## なぜ作ったか

アナログ回路は組み立てでつまずきがちです。部品の用意から、はんだ付けや配線のまちがいまで、回路そのものとは関係のないところで止まってしまいます。シミュレータなら組み立ては必要ありませんが、本物のアナログ信号を測れません。

Analog Mimic は、組み立てを省いて**アナログ信号処理とその測り方**に集中できるようにします。

| 使いかた | 中身 |
|---|---|
| 測り方を学ぶ | 回路を組まずに、本物の出力にプローブを当てて波形を見る。プローブの当て方、グランドの取り方、雑音の見分け方が身につく([講義](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures)、0〜8 章)。Arduino から入った人の入り口にも |
| 信号処理を試す | 配線はそのままで、ゲイン、遮断周波数、時定数などを命令で変えて、ふるまいの変化を見る |
| プロトタイピング | 何台かをつないで回路全体をまね、値が決まったら 1 段ずつ本物のアナログ回路に置きかえる |
| 信号源にする | 発振器、雑音、定電圧として 1 台あると便利 |

## できること

1 台のモジュールが次の回路のどれか 1 つになります。ゲイン、周波数、Q、しきい値、時定数などの定数は、範囲の中で自由に決められます。入力と出力は本物のアナログの電圧です(サンプリング 200 kHz、ADC と DAC は 12 ビット)。設定は、Arduino のライブラリから、V、Hz、µs などの物理の単位で行います。それぞれの回路を実機で確かめる講義があります(右の列)。

| 種類 | 回路 | 講義 |
|---|---|---|
| 増幅 | ボルテージフォロワ(素通し)、反転増幅・非反転増幅(ゲインを設定できる) | [0](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures/00_intro)、[1](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures/01_amplifier) |
| フィルタ | 1 次の LPF / HPF / APF、2 次の LPF / HPF / BPF / ノッチ / APF(Q は 0.1〜10 で自由に設定。ベッセル、バターワース、チェビシェフなどの特性も) | [2](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures/02_filter1st)、[3](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures/03_filter2nd) |
| 時間の処理 | 積分器、微分器、サンプル&ホールド、トラック&ホールド、スルーレート制限、遅延 | [4](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures/04_time) |
| 非線形 | シュミットトリガとウィンドウ比較器(デジタル出力)、ハード / ソフトクリッパ、不感帯、半波 / 全波整流、エンベロープ検出、ピークホールド | [5](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures/05_nonlinear) |
| 信号源と変調 | 定電圧、発振器(正弦波、三角波、方形波、のこぎり波)、VCO、白色 / ピンク雑音、AM / リング変調、PWM 変調、V/F 変換 | [6](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures/06_source) |
| 演算 | 対数 / 逆対数アンプ、二乗回路、平方根回路、実効値(True RMS) | [7](https://github.com/tkgktyk/analog-mimic-examples/tree/main/lectures/07_math) |

どのモードにも共通の設定として、基準電圧(Vref、信号のグランド)、出力のオフセット、出力の反転、デシメーション(遅い信号のために処理をゆっくりにする)があります。何台かをつないで、1 台に 1 つずつブロックを受け持たせることもできます。

## はじめかた

必要なもの:
- Analog Mimic のモジュール(MIMIC01)
- I²C の使えるマイコン(Arduino など)。[講義](https://github.com/tkgktyk/analog-mimic-examples)では **Arduino UNO R4 Minima** を使い、信号発生器(DAC)と 2 チャンネルのオシロスコープにもします。
- Arduino のライブラリ **AnalogMimic**(Arduino IDE の「ツール」→「ライブラリを管理」で `AnalogMimic` を検索)。配線、API、例は、ライブラリの README(英語)にあります:[tkgktyk/analog-mimic-arduino](https://github.com/tkgktyk/analog-mimic-arduino)

モジュールの電源は **VCC** から、マイコンと同じ電源で入れます(Arduino UNO なら 5 V)。アナログの範囲は電源の電圧に比例します(レシオメトリック)。I²C のプルアップ抵抗はモジュールについています。

次に読むもの:
- **アナログ回路を学ぶ**:[analog-mimic-examples](https://github.com/tkgktyk/analog-mimic-examples) の講義(日本語、Jupyter のノートブック)。1 回に 1 つの回路を、実機で測りながら学びます。
- **自分でスケッチを書く**:ライブラリの例(Arduino IDE の「ファイル」→「スケッチ例」→「AnalogMimic」)。

## ハードウェア

- **形と大きさ**:Pmod 形の 6 ピンのコネクタ、35.56 mm × 20 mm。SCL、SDA、GND、VCC は Pmod Type 6(I²C)の並びと同じで、1 番と 2 番のピンは、INT と RESET の代わりに GND と AOUT です。
- **アナログ入力のヘッダ**:3 ピン(AIN、V、GND)。V はセンサー用の電源の出力(逆接続の保護を通ったあとの VCC)で、ここからモジュールに電源を入れてはいけません。

![Mimic01 の基板](hardware/assembly/mimic01_20261029/mimic01.svg)

- **立てて使う**:ピンヘッダは L 字なので、6 ピン側をブレッドボードに挿すと基板が立ちます。アナログ入力の 3 ピンは上を向くので、ジャンパー線でつなぎます。場所を取らないので、何台も横に並べられます。

![ブレッドボードに立てて並べた Mimic01 の 3 台](docs/images/mimic_standing.jpg)

- **信号**:サンプリング 200 kHz、ADC と DAC は 12 ビットで、VCC に比例します。入力と出力の範囲は、およそ 0.1 V〜VCC − 0.1 V です。
- **中身**:入力と出力のオペアンプのバッファ、折り返しを防ぐフィルタ(AAF)、出力の階段をならすフィルタ(AIF)を、処理をするマイコンのまわりに組みこんでいます。

```mermaid
graph LR
    classDef plain fill:none,stroke:none,color:#000,font-weight:bold;
    classDef mcu fill:#f9f9f9,stroke:#333,stroke-width:1px;

    AIN(AIN):::plain
    AOUT(AOUT):::plain

    AIN --> ADC
    
    %% Subgraph for MCU
    subgraph PY32F071[PY32F071]
        ADC[Buffer/AAF/ADC]
        DSP[DSP<br>Analog emulator]
        DAC[DAC/AIF]
        
        ADC --> DSP --> DAC
    end

    DAC --> AOUT

    style PY32F071 fill:#e6f2ff,stroke:#0066cc,stroke-width:2px,stroke-dasharray:5 5
```

### I²C のアドレス
裏面の 2 つのはんだジャンパーでアドレスを選びます(電源を入れたときに読みます)。

| A1 | A0 | アドレス |
|---|---|---|
| 開放 | 開放 | 0x40 |
| 開放 | 短絡 | 0x41 |
| 短絡 | 開放 | 0x42 |
| 短絡 | 短絡 | 0x43 |

## オープンソースハードウェアの認証

Analog Mimic は、[Open Source Hardware Association(OSHWA)](https://certification.oshwa.org/) にオープンソースハードウェアとして認証されています。認証は基板の版ごとで、ファームウェアを更新しても、基板の版と認証は変わりません。

| 基板 | OSHWA UID | 認証日 | ハードウェアのファイル | 備考 |
|-------|-----------|-----------|----------------|-------|
| Mimic 01 | [JP000025](https://certification.oshwa.org/jp000025.html) | 2026-10-29 | [`hardware/assembly/mimic01_20260522/`](hardware/assembly/mimic01_20260522/) | 初版 |

ライセンス:ハードウェアは CERN-OHL-S-2.0、ファームウェアは GPL-3.0-only、ドキュメントは CC BY 4.0 です。くわしくは [LICENSE](LICENSE) を見てください。

## 開発者向け

ファームウェアのしくみ、レジスタの一覧、ビルドの方法、出力のタイミングの測定は、英語版の [For Developers](README.en.md#for-developers) にあります。
