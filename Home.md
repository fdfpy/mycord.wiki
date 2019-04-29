# ラズベリーパイ銘柄分析アプリ　セットアップ手順

## 1. 初めに

ラズベリーパイはすでに準備完了しているものとします。

## 2. Webサーバーをインストール

ラズベリーパイ上に簡易サーバー(Apache)を立ち上げます。Apache5をインストールします。

`$ sudo apt-get install apache2`


ブラウザにラズベリーパイ自身のIPアドレス(192.168.**.**)を入力し、、「It Works!」と表示されれば正常にApache2のインストールができています。

![apache2](https://user-images.githubusercontent.com/15305650/56881608-ed95bf80-6a9b-11e9-8fc6-467af7f43fb0.JPG)

## 3. PHP5のインストール

1行入力するだけでインストールできます。
$ sudo apt-get install php5

インストールが終われば、/var/wwwに移動します。

1
pi@raspberrypi ~ $ cd /var/www

/var/wwwに存在するindex.htmlファイルを閲覧していることになります。


