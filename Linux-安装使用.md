下载同windows

linux压缩包默认不含postgres数据库，需要手动安装或者使用已有的数据库

环境变量：

| 变量名 | 默认值          | 说明     |
| ------ | --------------- | -------- |
| `DB_HOST`   | `localhost` | 数据库主机，如果不用自己的数据库请删除，不懂千万不要改 |
| `DB_PORT`   | `5432` | 数据库端口，如果不用自己的数据库请删除，不懂千万不要改 |
| `DB_USER`   | `qms` | 数据库用户名，如果不用自己的数据库请删除，不懂千万不要改 |
| `DB_PASSWORD`   | `qms123456` | 数据库密码，如果不用自己的数据库请删除，不懂千万不要改 |
| `DB_NAME`   | `qms` | 数据库名称，如果不用自己的数据库请删除，不懂千万不要改 |

可以在系统的环境变量中增加，也可以在程序目录/config/.env文件中增加，.env文件的格式如下：
```
DB_TYPE=postgres
DB_USER=qms
DB_PASSWORD=123123
DB_NAME=qms
DB_HOST=192.168.31.1
DB_PORT=5432
```
一行一个变量，=前后不能有空格

.env文件的优先级大于系统环境变量

## 使用内置脚本安装数据库并设置QMediaSync为服务开机启动
- 下载压缩包并解压到目录，假定解压到了/mnt/QMediaSync_linux_x86_64
- 切换到该目录：```cd /mnt/QMediaSync_linux_x86_64```
- 执行初始化脚本：```sudo ./scripts/linux-init.sh -v 15 -u qms -p 123123 -h localhost```
- 等待脚本执行完成
- 启动QMediaSync测试是否成功：```./QMediaSync```
- 如果可以正常启动说明安装没有问题，按ctrl+c退出QMediaSync
- 将QMediaSync添加为系统服务并开机启动：```./scripts/linux-init.sh -i```
- 等待脚本执行完成
- 打开浏览器访问:http://ip:12333
- 如果正常打开并登录（用户名：admin   密码：admin123），说明安装完成
- 如果有问题，请将截图发给作者。

## 后续操作

重启服务
```bash
sudo systemctl restart qmediasync
```

停止服务
```bash
sudo systemctl stop qmediasync
```

启动服务
```bash
sudo systemctl start qmediasync
```