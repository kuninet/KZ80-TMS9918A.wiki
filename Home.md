# KZ80-TMS9918A KZ80シリーズ用 TMS9918Aビデオボード

## 概要

* KZ80シリーズなどのSBC8080バスに接続可能なTMS9918Aビデオボードです。TMS9918AはいわゆるMSX1パソコンに搭載されていたビデオLSIです。
* データシート上はVRAMはDRAMを使用する回路となっていますが、[参考URL](https://github.com/jblang/TMS9918A)の回路を参考にSRAMで動かしています。また、VRAMはTMS9918A経由でしかアクセスできません。
* 出力はコンポジットビデオ出力です。安価な液晶モニターだと正しいカラーが表示されないことがあります。

## KiCADデータ、基板製造データについて

* KiCADデータ、基板製造データは以下にあります。
    * https://github.com/kuninet/KZ80-TMS9918A/tree/master/KiCAD

![基盤写真](ims/KZ80-TMS9918A.jpg)

## 回路図&回路

![回路図](https://github.com/kuninet/KZ80-TMS9918A/blob/master/image/KZ80-TMS9918A.jpg)

* PDF版回路図は[こちら](https://github.com/kuninet/KZ80-TMS9918A/blob/master/image/KZ80-TMS9918A.pdf)です。
* この基板は、[参考URL](https://github.com/jblang/TMS9918A)の回路図を参考にSBC8080バスへTMS9918AビデオLSIを接続するものです。メモリーは32kBスタティックRAMを使用しています。(16kB分しか使ってません)
* TMS9918AからDRAMを駆動するためのRAS/CAS信号を74HCT04→74HCT574を使ってアドレスデータとして揃えてSRAMを駆動しています。
* コンポジットビデオ出力段の回路は[参考URL](https://github.com/jblang/TMS9918A)の回路を参考にエミッタフォロワ回路となっています。ビデオ信号のバイアスを調整したい場合はR4の抵抗値で調整ください。1kΩ〜1.5kΩぐらいが丁度よいと思われます。
* I/Oアドレスは$00,$08...のように$08単位に設定可能としています。MSX1とI/Oアドレスを合わせる場合は$98に設定がオススメ。
* SBC8080バスのデータバスとTMS9918Aがつながるところの端子番号がLSB、MSBが逆転しています。TMS9918Aは一般的なLSIとは異なりLSB、MSBが逆転しているのでこの接続で正しいものとなります。

## 部品表

|部品番号|仕様|数量|備考|
|:--|:--|:--|:--|
|U1|74HCT04|1||
|U2|74HC139|1||
|U3|74HC32|1||
|U4|TMS9918A|1||
|U5|74HCT04|1||
|U6,U7,U9|74HCT574|3||
|U8|HM62256|1|32kB スタティックRAM|
|C1,C2|22pF|2|積層セラミックコンデンサ|
|C3,C13|10μF|2|電解コンデンサ|
|C4〜13,14|0.1μF|10|積層セラミックコンデンサ|
|C15|470μF|1|電解コンデンサ|
|R1|180Ω|1|カーボン抵抗器|
|R2|0Ω|1|★短絡|
|R3|470Ω|1|カーボン抵抗器|
|R4|1kΩ|1|カーボン抵抗器|
|R5|2kΩ|1|カーボン抵抗器|
|J1|RJ-2410N/Y|1|基板用RCAジャック|
|J2|ピンヘッダ2x10|1||
|J3|L型ピンヘッダ1x06|1||
|J4,J5|ピンヘッダ2x04|2||
|JP1|ピンヘッダ1x3|1||
|L1|BL01RN1A1D2など|1|フェライトビーズ|
|Q1|2SC1815|1|NPNトランジスター|
|Y1|10.738635MHz水晶|1||

## 部品組付け等にあたっての注意

* TMS9918Aのクロックとして使用する10.738635MHz水晶振動子はデータシートによると±0.005%の精度を要求されるため、正確にこの値のものを使用してください。
* TMS9918Aと直接接続する74HCT04(インバーター)、74HCT574(オクタル・D-FF)はHCTタイプがおすすめです。

## ジャンパ設定(短絡)方法

* 以下の3つのジャンパを組み合わせてI/Oアドレスを設定します。
    * 例) I/Oアドレス $98に設定する場合
        * JP1:2-3 / JP5:1-2 / JP4:7-9 → $80+$00+$18

|アドレス|JP1|
|:--|:--|
|$00|1-2|
|$80|2-3|

|アドレス|JP5|
|:--|:--|
|$00|1-2|
|$20|3-4|
|$40|5-6|
|$60|7-8|

|アドレス|JP4|
|:--|:--|
|$00|1-2|
|$08|3-4|
|$10|5-6|
|$18|7-8|

## ソフトウェア

* 本ボードの動作確認で使用するソフトウェアは、参考URLとして挙げている[J.B. Langston氏のgithubにあるサンプル](https://github.com/jblang/TMS9918A/tree/master/examples)プログラムのI/Oアドレスを変更して再アセンブリ/コンパイルして使用するのが良いと思います。以下のプログラムが稼働することを確認しました。
    * [ascii.asm](https://github.com/jblang/TMS9918A/blob/master/examples/ascii.asm)
        * 濃青背景に白字でASCIIキャラクタ一覧が表示されます。
        * スタートアドレスを $4200や$8200等に変更 `org $8000`
        * [tms.asm](https://github.com/jblang/TMS9918A/blob/master/examples/tms.asm)の以下のI/Oアドレスを変更。元ソースはコレコビジョンに合わせているようです。
            * `tmsram:         equ $be                 ; TMS9918A VRAM port`
            * `tmsreg:         equ $bf                 ; TMS9918A register port`

        * 実行結果サンプル画像
            * ![イメージ1](img/ascii.png)

    * [mandel.asm](https://github.com/jblang/TMS9918A/blob/master/examples/mandel.asm)
        * カラードットでマンデルブロ集合図形が表示されます。
        * ソース移植のポイントはascii.asmといっしょです。
        * 実行結果サンプル画像
            * ![イメージ1](img/mandel.png)


* [J.B. Langston氏のgithubのサンプルのREADME](https://github.com/jblang/TMS9918A/blob/master/examples/README.md)に出ているとおり、Z80用のアランブラは[pasmo](http://pasmo.speccy.org/)を使用するのがおすすめです。
    * アセンブリコマンドの実例は以下になります。
        * 例) `$ pasmo --hex ascii.asm ascii.hex`
    * インテルHex形式のファイルが出力されますので、機械語モニターのロードコマンド等を使用してマイコンへ送信してください。

## 参考URL
* https://github.com/jblang/TMS9918A
* https://retrobrewcomputers.org/n8vem-pbwiki-archive/0/35845334/48860720/33053543/SRAM%20Replacement%20for%20TMS99x8%20VRAM.pdf