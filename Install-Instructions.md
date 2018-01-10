Welcome to the WC-Project wiki!

トイレ空室検知システム「Watcher of Compartment」を動かす為の手順を紹介します。

# 必要環境
* サーバーサイド
    * Apache
    * MySQL
    * PHP
* クライアントサイド
    * IE or Chrome 
* IoTゲートウェイ
    * Raspberry pi
    * Python3
    * [MoNoStick](https://mono-wireless.com/jp/products/MoNoStick/index.html)
* センサー
    * [TWE-Lite-DIP](https://mono-wireless.com/jp/products/TWE-Lite-DIP/index.html)
    * リードスイッチと磁石
    * 抵抗1MΩ
	* [TWELITE R-トワイライター](https://mono-wireless.com/jp/products/TWE-LITE-R/index.html)
    * コイン電池ホルダ
	* コイン電池
	* 14ピンソケット×2

# セットアップ手順

* サーバーのセットアップ
PCをサーバーマシンとして稼働だせるため、Apache、MySQL、PHPをインストールします
すぐにでも動かしてみたい方は[XAMPP](https://www.apachefriends.org/jp/index.html)をインストールしてください
XAMPPとは、Webアプリケーション開発に欠かすことのできないソフトウェアとそれ以外にもあると便利なツールを、無料で一括インストールすることができるパッケージのことです。
    * インストール手順
	ソフトウェアのインストール手順は先人たちがまとめた物がたくさんありますので、今回の開発で参考したリンクを載せます。
	    * [ApacheとPHPをWindows(64bit)にインストールする](http://www.jp.t2softworks.com/php/s401.htm)
        * [MySQLのダウンロードとインストール - Windows環境](https://webkaru.net/mysql/install-windows/)
	    * [MySQLの初期設定と動作確認 - Windows環境](https://webkaru.net/mysql/windows-confirmation/)
	* ソースのデプロイ
	Webアプリのソースはhtmlに格納されています。
	Apacheのドキュメンルートを好きなフォルダに設定し、htmlフォルダの中身をコピーしてください
	* DB構築
    *　[MySQLの初期設定と動作確認 - Windows環境](https://webkaru.net/mysql/windows-confirmation/)
　　　　DBへの動作確認が終わったあと、Databaseフォルダから、SQLを流して必要な表を構築していきます。
* 動作確認
Apache、MySQLを起動した状態で、ローカルでWebブラウザを起動し、localhostにアクセスします。以下の画面が表示されれた完成です。

* IoTゲートウェイのセットアップ
IoTゲートウェイのアプリケーションを動かすためにRaspberry piをセットアップします。
NOOBSを使って、Raspberry piにOS「Raspbian(ラズビアン)」をインストールします。[第56回「改めましてラズベリーパイの基本！(1) Raspberry Pi　NOOBSインストール 2017年度版」](http://deviceplus.jp/hobby/raspberrypi_entry_056/)
RaspbianにPython3をインストールします。
Raspbianのターミナルを立ち上げ以下のコマンドを入力
```
sudo apt-get update
sudo apt-get python3
```
python3のインストール後、versionを確認する
pythonのライブラリーをインストール
IoTGatewayフォルダのrequirements.txtを使います
ターミナルで以下のコマンドを実行して、パッケージを一括インストールします。
`pip3 install requirements.txt`
* MoNoStickのセットアップ
[メーカー公式サイト](https://mono-wireless.com/jp/products/TWE-APPS/App_Tag/download.html)からMoNoStick用の無線タグアプリをダウンロードしてインストールします。
ダウンロードしたファイルを解凍し、MoNoStickを親機として設定するため、App_Tag-Parent-BLUE-MONOSTICK.binをMoNoStickにインストールします。
App_Tag-Parent-BLUE-MONOSTICK.binをMoNoStickに書き込むため、メーカー提供の[Windows 用 TWELITE プログラマ](https://mono-wireless.com/jp/products/TWE-APPS/LiteProg/index.html)を使います。
* MoNoStickの設定変更
MoNoStickをPCに接続し、TeraTermなど使ってPCから設定変更します。
https://mono-wireless.com/jp/products/TWE-APPS/App_Tag/interactive.html#parent
UART出力の設定を0x00000020に変更し、UART出力をセミコロン区切り形式で出力させます。
そのほかの設定はデフォルトのまま。
* 動作確認
IoTGatewayフォルダのファイルをRaspberry piの任意の場所に格納します。
MoNoStickをRaspberry piに接続して、main.pyを実行します
※IoTGatewayは初回起動時にサーバを接続するので、動作させるにはまずサーバサイドを稼働しておく必要がある。


* センサーのセットアップ
* センサーの回路を作る
プリント基板のガイドに合わせてパーツをハンダ付けする。
プリント基板は今回のプロジェクトで設計したもの。回路設計ソフトのFritzingを使って確認できます（設計図はfritzingフォルダに格納している）

回路図
～図を貼る～

組み立て
～図を貼る～

TWE-Lite-DIPを設定する
TWE-Lite-DIPとMoNoStickが通信できるよう設定変更する
* メーカー公式の無線タグアプリのインストール
TWE-Lite-DIPをTWELITE R-トワイライターに接続します。
[メーカー公式サイト](https://mono-wireless.com/jp/products/TWE-APPS/App_Tag/download.html)からMoNoStick用の無線タグアプリをダウンロードしてインストールします。
ダウンロードしたファイルを解凍し、TWE-Lite-DIPを親機として設定するため、App_Tag-EndDevice-BLUE.binをTWE-Lite-DIPにインストールします。
アプリのインストールはMoNoStick同様メーカー提供の[Windows 用 TWELITE プログラマ](https://mono-wireless.com/jp/products/TWE-APPS/LiteProg/index.html)を使います。
* インタラクティブモードでの設定変更
TWE-Lite-DIPをTWELITE R-トワイライターに接続し、TeraTermからインタラクティブモードに接続します[メーカー公式手順](https://mono-wireless.com/jp/products/TWE-APPS/App_Tag/interactive.html#enddevice)
設定例：
～図を貼る～
* 動作確認
TWE-Lite-DIPとMoNoStickを使って動作確認します。
TeratermでMonoStickに接続し、通信を待ち受ける状態にします。
作成したセンサーに電池をセットします。
正常に動作するとおよそ5秒間隔でMonoStickにデータが届きます。MoNoStickに届いたデータはTeratermに表示される。