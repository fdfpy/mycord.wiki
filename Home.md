# ラズベリーパイ銘柄分析アプリ　セットアップ手順

1. 初めに
ラズベリーパイはすでに準備完了しているものとします。

2. Webサーバーをインストール

ラズベリーパイ上に簡易サーバー(Apache)を立ち上げます。Apache5をインストールします。

1
$ sudo apt-get install apache2

ブラウザにラズベリーパイ自身のIPアドレス(192.168.**.**)を入力し、、「It Works!」と表示されれば正常にApache2のインストールができています。

　~~~
　class Hoge
　  def hoge
　    print 'hoge'
　  end
　end
　~~~