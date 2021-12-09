# InfluxDB install
###### 1.Raspberry Pi OSのバージョンを確認

　下記3の処理でOS名を記述する必要あり。

```bash
$ cat /etc/os-release
PRETTY_NAME="Raspbian GNU/Linux 10 (buster)"
NAME="Raspbian GNU/Linux"
VERSION_ID="10"
VERSION="10 (buster)"
VERSION_CODENAME=buster
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"

```

###### 2.aptコマンドでパッケージ管理

```bash
$ curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
```

3.`influxdb.list`というファイルに文字列を書き込む

```text
echo "deb https://repos.influxdata.com/debian buster stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
```

###### 4.apt-getを使ってインストール

```bash
$ sudo apt-get update
$ sudo apt-get install influxdb
```

###### 5.influxdb にて　databaseを作成する

```bash
$ influx  
$ create database uecs  
$ show databases  
uecs が作成されていることを確認してください。  

```