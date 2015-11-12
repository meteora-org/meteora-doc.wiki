## Node and Java server

node.js、npmのインストール

```
# sudo yum install epel-release
sudo yum install nodejs npm --enablerepo=epel
# sudo yum install gcc gcc-c++
```

Javaのインストール

```
sudo yum install java-1.8.0-openjdk java-1.8.0-openjdk-devel
sudo alternatives --config java # 1.8を選択
```

必要なディレクトリの作成

```
sudo mkdir /opt/app
sudo chown ec2-user:ec2-user /opt/app
sudo mkdir /var/log/meteora
sudo chown ec2-user:ec2-user /var/log/meteora
```

## Mysql server

#### インストール

mysql-serverのインストール

```
$ rpm -i http://dev.mysql.com/get/mysql57-community-release-el6-7.noarch.rpm
$ yum install mysql-community-server
$ service mysqld start   
```

パスワードを無効にする

```
$ grep password /var/log/mysqld.log # 初期パスワードを確認
$ vim /etc/my.cnf 
  + validate_password=OFF
$ service mysqld restart
$ mysql -uroot -p
mysql> SET PASSWORD= '';
```

#### レプリケーション

my.cnfの変更

``` my.cnf
#master
server-id=10 
log_bin=/var/lib/mysql/master.info

#slave
server-id=11
```

master,slave両方で再起動

```
sudo mysqld restart
```

masterでreplユーザーを作成

```
CREATE USER 'repl'@'%' IDENTIFIED BY '';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
```

slaveでmasterを設定

```
CHANGE MASTER TO MASTER_HOST='52.69.199.175', MASTER_USER='repl', MASTER_PASSWORD='';
```

master で dump をとる

```
mysqldump -uroot --master-data=1 --single-transaction --all-databases --flush-logs > /tmp/replication.mysqldump;
```

slave に dump を入れ、SLAVE START する

```
mysql -uroot -p < replication.mysqldump;
start slave;
```


#### スキーマ作成

```
CREATE SCHEMA IF NOT EXISTS `meteora` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci ;
CREATE USER 'meteora-usr'@'%' ;
GRANT ALL PRIVILEGES ON TABLE `meteora`.* TO 'meteora-usr'@'%' IDENTIFIED BY "" ;
```
