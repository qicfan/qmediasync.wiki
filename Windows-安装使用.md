1. 请在[Release](https://github.com/qicfan/qmediasync/releases)页面下载Windows和您所用架构的压缩包
2. 解压
3. 打开QMediaSync.exe
4. 打开浏览器，输入：http://127.0.0.1:12333
5. 按照提示选择数据库配置，最后保存，QMediaSync会自动退出
6. 重新打开QMediaSync.exe

### 软件启动后会在通知栏添加图标，如果要退出本软件，需要通知栏右键-退出；否则无法完全退出
7. 打开浏览器，输入：http://127.0.0.1:12333
8. 使用用户名admin  密码admin123登录
9. 如果要退出，请在右键QMediaSync的托盘图标，选择：退出程序

### 数据库选择
- 如果你不懂这些东西，选择Sqlite
- 如果你有已经安装好的Postgres数据库，可以在数据库配置页面输入连接信息来使用。

Postgres安装方式：
1. 下载安装包，连接:[https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
2. 在该页面上选择14或者15版本，然后下载windows_x86-64版本即可
<img width="1905" height="938" alt="image" src="https://github.com/user-attachments/assets/615729fe-0d41-4df8-9da0-1d7c0f4e624b" />
3. 安装下载好的软件
4. 打开QMediaSync进行数据库配置
5. 重启QMediaSync使用

