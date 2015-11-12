# Node.js

node.js、npmのインストール

```
# sudo yum install epel-release
sudo yum install nodejs npm --enablerepo=epel
# sudo yum install gcc gcc-c++
```

必要なディレクトリの作成

```
sudo mkdir /opt/app
sudo chown ec2-user:ec2-user /opt/app
sudo mkdir /var/log/meteora-web
sudo chown ec2-user:ec2-user /var/log/meteora-web
```
