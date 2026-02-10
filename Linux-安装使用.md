1. 请在[Release](https://github.com/qicfan/qmediasync/releases)页面下载Linux和您所用架构的压缩包
2. 解压
3. 打开QMediaSync
4. 打开浏览器，输入：http://127.0.0.1:12333
5. 按照提示选择数据库配置，最后保存，QMediaSync会自动退出
6. 重新打开QMediaSync
7. 打开浏览器，输入：http://127.0.0.1:12333
8. 使用用户名admin  密码admin123登录

### 数据库选择
- 如果你不懂这些东西，选择Sqlite
- Linux版本**没有**内嵌的Postgres数据库。
- 如果你有已经安装好的Postgres数据库，可以在数据库配置页面输入连接信息来使用。