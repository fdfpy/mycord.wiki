# ラズベリーパイ銘柄分析アプリ　セットアップ手順

## 1. 初めに

ラズベリーパイはすでに準備完了しているものとします。

## 2. Webサーバーをインストール

ラズベリーパイ上に簡易サーバー(Apache)を立ち上げます。Apache5をインストールします。

`$ sudo apt-get install apache2`


ブラウザにラズベリーパイ自身のIPアドレス(192.168.**.**)を入力し、、「It Works!」と表示された下記画面が表示されれば正常にApache2のインストールができています。

![apache2](https://user-images.githubusercontent.com/15305650/56881608-ed95bf80-6a9b-11e9-8fc6-467af7f43fb0.JPG)

## 3. PHP5のインストール

1行入力するだけでインストールできます。

`$ sudo apt-get install php7.0`

インストールが終われば、/var/wwwに移動します。

`pi@raspberrypi ~ $ cd /var/www`

/var/wwwに存在するindex.htmlファイルを閲覧していることになります。

![1](https://user-images.githubusercontent.com/15305650/56883858-e3c38a80-6aa2-11e9-98d8-e1ff8dbec32d.JPG)


