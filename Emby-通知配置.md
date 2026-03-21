## 支持的通知类型

目前支持以下Emby通知：
- **媒体入库**：自动提取媒体信息且发送入库消息
- **媒体删除**：发送删除通知
- **播放开始**：发送播放开始通知
- **播放暂停**：发送播放暂停通知
- **播放停止**：发送播放停止通知

测试过的Emby版本：4.9.1.90，其他版本是否可用未知

通知地址：**http://qmediasync_ip:12333/emby/webhook**

下面是详细的配置步骤：
1. 生成Emby API Key
   - 打开Emby首页
   - 点击右上角齿轮图标（右数第一个）进入控制台
   - 在左侧菜单的最下面找到**高级**菜单下的**Api 密钥**，点击进入Api 密钥页面
   - 点击**新建Api 密钥**按钮（在页面中间）
   - 在弹出的对话框中输入一个应用名称，可以叫qmediasync或者自定义，然后点击确定
   - 在Api 密钥页面复制刚才添加的密钥（日期上面那一串字符）
<img width="800" alt="image" src="https://github.com/user-attachments/assets/17ed23b7-dfb3-4269-b557-f3f1e65c0d6b" />

2. 添加Emby通知
   - 进入控制台
   - 在左侧菜单找到**XXX 首选项**下的**通知**，点击进入通知页面（XXX是当前登录用户的名字）
   - 点击**添加通知**按钮，选择**Webhooks**
   - 在弹出的对话框中输入：
      - 名称：QMediaSync或自定义
      - 网址：QMediaSync地址/emby/webhook，例如：http://192.168.0.2:12333/emby/webhook    将 http://192.168.0.2:12333 替换为你访问QMediaSync的地址即可，该地址必须能被Emby访问到
     - 请求内容类型：选择application/json
     - Events勾选：
         - 媒体库：已添加新媒体、媒体已移除（不要勾选**按剧集和专辑对通知进行分组**）
         - 播放：开始、暂停、取消暂停、停止（目前不支持，后续添加**播放时复制**功能时需要）
  - 点击保存按钮
<img width="500" alt="image" src="https://github.com/user-attachments/assets/efd847f6-308b-4668-a31d-dbfb330f4e28" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/ff277b4e-dd8a-45fb-aa89-0d06557e58fd" />

3. QMediaSync添加Emby配置
    - 进入QMediaSync
    - 左侧菜单找到**系统设置** 下的 **Emby**，点击进入Emby设置页面
    - 输入**Emby服务器地址**和**Emby API密钥**，这个密钥就是上面在emby中添加且复制的**Api 密钥**；Emby服务器地址只需要到端口号即可，如：http://192.168.0.2:8096
    - 点击**保存设置**
    - 重启QMediaSync（docker就重启容器，windows重启软件）
  
<img width="1157" height="601" alt="image" src="https://github.com/user-attachments/assets/38b179ca-5221-486c-9d62-889ac2b5c246" />

-----
**以上就是全部设置**

后续Emby有新媒体入库时会自动触发媒体信息提取然后发送入库通知

所有提取记录都可以在**下载队列**页面查看（只保留三天内的记录）