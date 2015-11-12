### Instance

|IP|SSH|Content|
|-------|------|------|
| 52.192.150.36 | `ssh -i "tokyo.pem" ec2-user@52.192.150.36` | Java |
| 52.192.150.26 | `ssh -i "tokyo.pem" ec2-user@52.192.150.26` | MySQL Master |
| 52.192.148.251 | `ssh -i "tokyo.pem" ec2-user@52.192.148.251` | MySQL Slave |
| 52.192.157.125 | `ssh -i "tokyo.pem" ec2-user@52.192.157.125` | Jenkins |

上記のインスタンスにSSHで接続するには以下を行ってください。

1. [tokyo.pem](https://raw.githubusercontent.com/meteora-org/meteora-doc/master/tokyo.pem) をダウンロード
1. `chmod 400 tokyo.pem` でパーミッション変更

### MySQL

|Role|Connect|
|-------|------|------|
| Master | `mysql -h52.192.150.26 -umeteora-usr` |
| Slave | `mysql -h52.192.148.251 -umeteora-usr` |

### Links

- Web: http://52.192.150.36:3000/
- API: http://52.192.150.36:8081/
- Jenkins: http://52.192.157.125:8080/