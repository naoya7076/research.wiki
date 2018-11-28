# シリアル通信
データを送受信するための伝送路を1本、または2本使用して、データを1ビットずつ連続的に送受信する通信方式です。少ない信号線での接続が可能であるため、線材や中継装置のコストが抑えられるなどのメリットがあります。
## RS-232C
パソコンに標準で搭載されるなど、最も広く使われているシリアル通信規格です。「EIA-232」とも呼ばれます。各信号線の目的やタイミングのほか、接続コネクタも規定されています（D-SUB 25ピンまたはD-SUB 9ピン）。現在は信号線の追加などで規格が改訂され、正式名称は「ANSI/EIA-232-E」。しかし、現在でも一般には「RS-232C」と呼ばれています。
- [シリアル通信の基礎知識 - RS-232C](https://www.contec.com/jp/support/basic-knowledge/daq-control/serial-communicatin/)
- [RaspberryPiでRS232C機器を制御した](https://qiita.com/nannja/items/9d30a810b073a97a7ae5)
- [Welcome to pySerial’s documentation](https://pythonhosted.org/pyserial/)
# **DDS**
Direct Digital Synthesis (ダイレクトデジタル合成)：DDSは正弦波(変調または非変調)や任意波形のようなアナログ波形をデジタル生成する方式。
直線化を実現するほとんどの場合、デジタル化された波形例が保存され、その値はD/Aコンバータにクロック出力される。クロックレートを変化させることで周波数が変わる。レート変化と利得要因への変更によって信号の変調が可能。マイコンとの通信はSPI通信を用いる
## SPI通信
- [**Raspberry Pi でSPI通信**](http://shibafu3.hatenablog.com/entry/2018/08/23/144016)
## AD9833
- [AD9833overview](https://www.analog.com/jp/products/ad9833.html#product-overview)
- [AD9833やAD9851など使えるDDS7選と使い方](https://xn--p8jqu4215bemxd.com/archives/3752#DDS-4)
- [ESP32で波形信号発生モジュールAD9833を制御してサイン波を発生させてみる](https://www.mgo-tec.com/blog-entry-esp32-ad9833-wave-generator-sign.html)
- [プログラマブル波形発生器「AD9833」による三角波/サイン波の発生](https://tomosoft.jp/design/?p=11811)