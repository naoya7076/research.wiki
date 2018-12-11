# プレゼン作成資料
## シリアル通信
- [64bitで動かす](https://fujori.com/access-excel-vba/easycomm-64bit-office/)
## 回路図
- [これからの回路図は Upverter で書くことにしよう](https://qiita.com/exabugs/items/a8b3b399160cdd5ee47a)
- [Arduino、Raspberry Piの回路図を作成する](https://qiita.com/mininobu/items/74e690999b9901a31ae0)
## 論文
- [論文の読み方](http://lafrenze.hatenablog.com/entry/2015/08/04/120205)
## プレゼン
### デザイン
- [デザイナーに言われた「非デザイナーが気をつけるべきデザインの4原則」](https://qiita.com/Yama-to/items/cb7f280b44a14c898418)

# DDS modules
## SPI通信
- [**Raspberry Pi でSPI通信**](http://shibafu3.hatenablog.com/entry/2018/08/23/144016)
## AD9833
- [AD9833overview](https://www.analog.com/jp/products/ad9833.html#product-overview)
- [AD9833やAD9851など使えるDDS7選と使い方](https://xn--p8jqu4215bemxd.com/archives/3752#DDS-4)
- [ESP32で波形信号発生モジュールAD9833を制御してサイン波を発生させてみる](https://www.mgo-tec.com/blog-entry-esp32-ad9833-wave-generator-sign.html)
- [プログラマブル波形発生器「AD9833」による三角波/サイン波の発生](https://tomosoft.jp/design/?p=11811)
# DDS
Direct Digital Synthesis (ダイレクトデジタル合成)：DDSは正弦波(変調または非変調)や任意波形のようなアナログ波形をデジタル生成する方式。
直線化を実現するほとんどの場合、デジタル化された波形例が保存され、その値はD/Aコンバータにクロック出力される。クロックレートを変化させることで周波数が変わる。レート変化と利得要因への変更によって信号の変調が可能。マイコンとの通信はSPI通信を用いる
## DDSモジュールAD9833設定方法(簡易説明)
[詳しいリンク](https://www.analog.com/media/jp/technical-documentation/application-notes/AN-1070_jp.pdf)
### 1.周波数設定データの計算方法
設定データ=入力周波数(設定したい周波数=1Hz単位)÷25,000,000×2 の 28 乗
### 2.DDS に送信するデータ(周波数レジスタは 2 個ありますが、1 のみ使用しています)
データは前項の 28 ビット周波数データを上下 14 ビットずつ送出。
1. 0000 0000 0000 0000 (LSB 側データ 14 ビットを送出するコマンド)
2. 01+下位 14 ビットデータ(合計16ビット)
3. 0001 0000 0000 0000 (MSB 側データ 14 ビットを送出するコマンド)
4. 01+上位 14 ビットデータ(合計16ビット)
### 3.DDS に出力する信号
1. SCLK:入力クロック信号 常時 H レベル ↓エッジでデータをラッチ
2. SDATA:データ 16 ビットで MSB から送信
3. FSYNC:チップセレクト機能、L レベルで選択(チャンネル選択操作されたチャンネルのみ選択)
## 補足
### 上位ビットと下位ビット
上位ビット=MSB
下位ビット=LSB
> 1001 0101 0101 0110

上位4ビット:1001
下位4ビット:0110