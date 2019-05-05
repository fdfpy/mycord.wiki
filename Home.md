# ラズベリーパイ銘柄分析アプリ　セットアップ手順

## 1. 初めに

ラズベリーパイはすでに準備完了しているものとします。

## 2. Webサーバーをインストール

ラズベリーパイ上に簡易サーバー(Apache)を立ち上げます。Apache5をインストールします。

`$ sudo apt-get install apache2`


ブラウザにラズベリーパイ自身のIPアドレス(192.168.**.**)を入力し、、「It Works!」と表示された下記画面が表示されれば正常にApache2のインストールができています。

![apache2](https://user-images.githubusercontent.com/15305650/56881608-ed95bf80-6a9b-11e9-8fc6-467af7f43fb0.JPG)

## 3. PHP7のインストール

1行入力するだけでインストールできます。

`$ sudo apt-get install php7.0`

/etc/apache2/envvarsファイルをオープンし、
export APACHE_RUNUSER=www-data → pi
に変更してください。これを実施しないとユーザーpiで様々な操作ができません。

![1](https://user-images.githubusercontent.com/15305650/56883858-e3c38a80-6aa2-11e9-98d8-e1ff8dbec32d.JPG)


[numpy,pandasインストール](https://karaage.hatenadiary.jp/entry/2018/10/05/073000)とある。pandasをインストールする

`$ sudo apt-get install python3-pandas`


## 4. Sambaのインストール

Sambaをインストールします。WindowsとRapberry Piでのファイルのやり取りが便利になります。

`sudo apt-get install samba`

smb.confファイルをオープンします。

`sudo emacs /etc/samba/smb.conf`

下記をコピーします。

--- コピーここから ---

[pi]
path = /home/pi
read only = No
guest ok = Yes
force user = pi


[www]
path = /var/www
read only = No
guest ok = Yes
force user = pi


--- コピーここまで ---


サーバーを起動させます。

`sudo systemctl restart smbd`

`sudo systemctl restart nmbd`



## 5. ファイルの配置

コードは[こちら](https://github.com/fdfpy/mycord)にある。

htmlフォルダは,　/var/www 直下に配置する。また、stockフォルダは、 /home/pi/Desktop 直下に配置すること

## 6. 必要なパッケージのインストール

    関連するパッケージをインストールします。

### 6.1 sqlite3,jsmのインストール

`sudo apt-get install sqlite3`

`pip3 install jsm`

jsmがインストールされたディレクトリが下記であることを確認すること。違う場所にインストールされていれば、下記ディレクトリに移動させること

`/usr/local/lib/python3.5/dist-packages/jsm`

## 7. GitへのPUSH

変更したファイルをGitへpushするためには下記の2手順を実施する。

(1)対象フォルダにて、右クリック →  Git コミット(C) -> "master"
(2)対象フォルダにて、右クリック →  TortoiseGit →　プッシュ

## 8. Source Code

[こちら](https://github.com/fdfpy/mycord)をクリックしてください。
https://github.com/fdfpy/mycord

## 8. 本アプリの概要

本アプリの概要は[こちら](https://qiita.com/NT1123/items/3082b2d9f456b57616db)をご覧ください
