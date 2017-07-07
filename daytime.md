Linux中的时间服务。
## 安装
daytime在xinetd中
### Ubuntu
```
sudo apt-get install xinetd
```
### CentOS
```
sudo yum install xinetd
```
## 开启daytime服务
- 进入xinetd目录：cd /etc/xinetd.d/
- 编辑daytime文件（Ubuntu中：daytime； CentOS中：daytime-stream、daytime-dgram）。
  - 将文件里面disable后面的yes改为no
- 重启xinetd服务（不同系统环境有不同方法）
  - sudo /etc/init.d/xinetd restart
  - sudo service xinetd restart
  - sudo systemctl restart xinetd