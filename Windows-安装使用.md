### v0.12.22版本以后，windows的数据库和临时文件都放置在%LOCALAPPDATA%\QMediaSync目录，如果要删除软件，请手动删除该目录
### 软件启动后会在通知栏添加图标，如果要退出本软件，需要通知栏右键-退出；否则无法完全退出


1. 请在[Release](https://github.com/qicfan/qmediasync/releases)页面下载Windows和您所用架构的压缩包
2. 解压
3. 打开QMediaSync.exe
4. 启动后控制台窗口可以关闭不影响程序运行
5. 如果要退出，请在右键QMediaSync的托盘图标，选择：退出程序

windows版本内置了Postgres数据库，请确保本机没有安装postgresql和5432端口没有被占用，否则请添加环境变量来使用已有的postgres，环境变量如下：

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
