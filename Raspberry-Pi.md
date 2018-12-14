# Input
## Spidev
- [SPIインターフェースの使い方](https://toragi.cqpub.co.jp/Portals/0/backnumber/2006/06/p153-154.pdf)
- [Raspberry PiでA/DコンバーターMCP3002を使ってAD変換をしました](http://tekitoh-memdhoi.info/views/745)
## 資料
### MCP3008
- [MCP3008データシート](http://akizukidenshi.com/download/ds/microchip/mcp3008.pdf)
### ASCIIコード
先頭の0xは16進数で表すための数字
- [ASCIIコード表](http://www3.nit.ac.jp/~tamura/ex2/ascii.html)
# Output
## シリアル通信
データを送受信するための伝送路を1本、または2本使用して、データを1ビットずつ連続的に送受信する通信方式です。少ない信号線での接続が可能であるため、線材や中継装置のコストが抑えられるなどのメリットがあります。
## RS-232C
パソコンに標準で搭載されるなど、最も広く使われているシリアル通信規格です。「EIA-232」とも呼ばれます。各信号線の目的やタイミングのほか、接続コネクタも規定されています（D-SUB 25ピンまたはD-SUB 9ピン）。現在は信号線の追加などで規格が改訂され、正式名称は「ANSI/EIA-232-E」。しかし、現在でも一般には「RS-232C」と呼ばれています。
- [シリアル通信の基礎知識 - RS-232C](https://www.contec.com/jp/support/basic-knowledge/daq-control/serial-communicatin/)
- [RaspberryPiでRS232C機器を制御した](https://qiita.com/nannja/items/9d30a810b073a97a7ae5)
- [Pythonとハードウェア　PythonでRS232Cを利用する](https://qiita.com/nonbiri15/items/2211547da4dc9abcc321)
- [Welcome to pySerial’s documentation](https://pythonhosted.org/pyserial/)
## USB
`/dev/ttyUSB0`
## コマンド
- ### shutdown
`sudo shutdown -h now`

## 資料
- [Pin Mappings](https://docs.microsoft.com/en-us/windows/iot-core/learn-about-hardware/pinmappings/pinmappingsrpi) 