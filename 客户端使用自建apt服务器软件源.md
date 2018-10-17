# 客户端使用apt自建软件源

1. step.1 下载软件源公钥匙并增加到apt-key中
```
$ wget http://apt-server/key.pub
$ sudo apt-get add key.pub
```

2. step.2 添加软件源
```
sudo touch /etc/apt/sources.list.d/private-soft.list
sudo echo "deb http://apt-server soft/" > /etc/apt/sources.list.d/private-soft.list
```

3. step.3 更新软件源
```
sudo apt-get update
```