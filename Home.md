Welcome to the uecs2influxdb wiki!
### ライブラリインストール  
```
$ sudo apt-get -y update  
$ sudo apt-get -y install git python3-pip python3-pandas python3-influxdb  
$ sudo pip3 install xmltodict  
```
### uecs2influxdbをデプロイ
```
cd /opt
sudo git clone https://github.com/y-ookuma/uecs2influxdb.git
sudo chown pi:pi -R /opt/uecs2influxdb
sudo chmod +x -R /opt/uecs2influxdb
```

### Influxdb データベースを作成する
[https://github.com/y-ookuma/uecs2influxdb/wiki/InfluxDB-install](https://github.com/y-ookuma/uecs2influxdb/wiki/InfluxDB-install)

### 自動起動を設定する
```
$ sudo systemctl start influxdb.service
$ sudo systemctl enable influxdb.service
```