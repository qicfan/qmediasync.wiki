1. 请在[Release](https://github.com/qicfan/qmediasync/releases)页面下载Windows和您所用架构的压缩包
2. 解压
3. 打开QMediaSync.exe
4. 打开浏览器，输入：http://127.0.0.1:12333
5. 按照提示选择数据库配置，最后保存，QMediaSync会自动退出
6. 重新打开QMediaSync.exe
7. 打开浏览器，输入：http://127.0.0.1:12333
8. 使用设置的管理员用户名密码登录
9. 如果要退出，请在右键QMediaSync的托盘图标，选择：退出程序
### 软件启动后会在通知栏添加图标，如果要退出本软件，需要通知栏右键-退出；否则无法完全退出

### 数据库选择
- 如果你不懂这些东西，选择Sqlite，但是读写频繁时可能会锁库，导致授权token刷新失败等。
- 如果你有已经安装好的Postgres数据库，可以在数据库配置页面输入连接信息来使用。

### Postgres安装方式：
1. 下载安装包，连接:[https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
2. 在该页面上选择14或者15版本，然后下载windows_x86-64版本即可
<img width="500" alt="image" src="https://github.com/user-attachments/assets/615729fe-0d41-4df8-9da0-1d7c0f4e624b" />

3. 安装下载好的软件,安装流程：
<img width="708" height="549" alt="微信图片_20260228171602_17_41" src="https://github.com/user-attachments/assets/1b5df9ae-ec60-40fd-86dc-c0b6ac7c9154" />
<img width="708" height="549" alt="微信图片_20260228171626_18_41" src="https://github.com/user-attachments/assets/3f11cc87-3821-4ef0-9f9c-bbba694ec662" />
<img width="708" height="549" alt="微信图片_20260228171653_19_41" src="https://github.com/user-attachments/assets/08893f30-8b7c-447d-ad1f-539490cff9a0" />
<img width="708" height="549" alt="微信图片_20260228171721_20_41" src="https://github.com/user-attachments/assets/bc19280b-26e4-479f-8373-9fff0f0f91be" />
<img width="708" height="549" alt="微信图片_20260228171751_21_41" src="https://github.com/user-attachments/assets/508c6ddb-6424-496a-85fc-cfe88d0a5dfb" />

4. 然后一路下一步直到完成，数据库服务会自动添加并开机启动。
5. 打开QMediaSync进行数据库配置
6. 重启QMediaSync使用

