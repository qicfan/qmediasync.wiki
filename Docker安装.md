### 如果使用内嵌postgres数据库，只能使用bridge模式，**不能使用host模式**
#### 创建数据目录，可在shell操作也可在nas可视化环境操作
```bash
mkdir -p /vol1/1000/docker/postgres/data
mkdir -p /vol1/1000/docker/qmediasync/config
mkdir -p /vol1/1000/网盘
```

### 使用 Docker Compose 和 外置 Postgres容器

1. 没有postgres容器的情况（compose含postgres容器）,飞牛系统为例，其他系统自己修改路径

```
services:
  # 数据库服务
  postgres:
    image: postgres:latest          # 使用官方 Postgres 镜像
    container_name: postgres        # 指定容器名称
    environment:
      POSTGRES_USER: postgers          # 数据库用户名
      POSTGRES_PASSWORD: "123123"      # 数据库密码
      POSTGRES_DB: postgres            # 默认创建的数据库名
    ports:
      - "5432:5432"                  # 将端口映射到宿主机，便于外部连接
    volumes:
      - /vol1/1000/docker/postgres/data:/var/lib/postgresql/data # 数据持久化

  qmediasync:
    image: qicfan/qmediasync:latest
    container_name: qmediasync
    restart: always
    depends_on:
      - postgres                       # 确保 postgres 服务先启动
    ports:
      - "12333:12333"                  # Web后台管理端口
      - "8095:8095"                    # Emby代理端口,302需要访问该端口
      #- "12332:12332"                 # https Web后台管理端口的
      #- "8094:8094"                   # https Emby代理端口
    volumes:
      - /vol1/1000/docker/qmediasync/config:/app/config           # 必须有，运行日志和数据
      - /vol1/1000/网盘:/media         # 用来存放strm和元数据的目录，必须有，前后路径都可以自定义
```

2. 已有postgres容器的情况：
```
services:
  qmediasync:
    image: qicfan/qmediasync:latest
    container_name: qmediasync
    restart: always
    ports:
      - "12333:12333"                  # Web后台管理端口
      - "8095:8095"                    # Emby代理端口,302需要访问该端口
      #- "12332:12332"                 # https Web后台管理端口的
      #- "8094:8094"                   # https Emby代理端口
    volumes:
      - /vol1/1000/docker/qmediasync/config:/app/config           # 必须有，运行日志和数据
      - /vol1/1000/网盘:/media         # 用来存放strm和元数据的目录，必须有，前后路径都可以自定义
```

3. 启动容器
- 首次启动容器访问http://ip:12333会进入配置界面
- 依次选择, 如图：

<img width="810" height="769" alt="微信图片_20260228115206_13_41" src="https://github.com/user-attachments/assets/1ebf88a5-d843-4537-9a20-8dd9cdffc9fc" />
<img width="775" height="890" alt="微信图片_20260228115220_14_41" src="https://github.com/user-attachments/assets/5b4498c2-1d1d-495e-8285-b214162d4eb4" />
<img width="981" height="1228" alt="微信图片_20260228115553_15_41" src="https://github.com/user-attachments/assets/71f825f2-2a45-45de-9735-b4135b5cdd51" />

- 保存后，重启容器，再次进入http://ip:12333
- 使用默认用户名密码：admin:admin123登录

### 使用 Docker Compose 和 内置 Postgres
#### 内置Postgres可以简化安装过程，但是稳定性欠佳，推荐使用外置Postgres容器

1. Docker Compose
```
services:
  qmediasync:
    image: qicfan/qmediasync:latest
    container_name: qmediasync
    restart: always
    ports:
      - "12333:12333"                  # Web后台管理端口
      - "8095:8095"                    # Emby代理端口,302需要访问该端口
      #- "12332:12332"                 # https Web后台管理端口的
      #- "8094:8094"                   # https Emby代理端口
    volumes:
      - /vol1/1000/docker/qmediasync/config:/app/config           # 必须有，运行日志和数据
      - /vol1/1000/网盘:/media         # 用来存放strm和元数据的目录，必须有，前后路径都可以自定义
```
启动容器
- 首次启动容器访问http://ip:12333会进入配置界面
- 如图选择：
<img width="810" height="769" alt="微信图片_20260228115206_13_41" src="https://github.com/user-attachments/assets/1ebf88a5-d843-4537-9a20-8dd9cdffc9fc" />
<img width="790" height="885" alt="微信图片_20260228120816_16_41" src="https://github.com/user-attachments/assets/f1312546-7b9d-4605-a06b-49bb36857fa0" />

- 保存后，重启容器，再次进入http://ip:12333
- 使用默认用户名密码：admin:admin123登录

## 目录映射说明

| 容器内路径    | 宿主机路径                           | 说明                     |
| ------------- | ------------------------------------ | ------------------------ |
|`/var/lib/postgresql/data` | `/vol1/1000/docker/postgres/data` | postgres数据库目录，用来持久化数据库，否则重构postgres容器数据就没了|
| `/app/config` | `/vol1/1000/docker/qmediasync/config` | 配置文件、数据、日志目录   |
| `/media`      | `/vol1/1000/网盘`                    | 存放 STRM 和元数据的目录 |

## 环境变量

| 变量名 | 默认值          | 说明     |
| ------ | --------------- | -------- |
| `TZ`   | `Asia/Shanghai` | 时区设置 |
| `GUID`   |  | 用来启动QMediaSync的用户ID，飞牛下可以传入1000 |
| `GPID`   |  | 用来启动QMediaSync的用户组ID，飞牛下可以传入1001 |

**GUID**和**GPID**必须成对设置不能只设置一个，如果你不设置该变量，默认以root用户启动。
如果要跟其他容器联动，请使用一致的GUID和GPID。比如QMeidaSync里设置了GUID=1000，GPID=1001，Emby中也要对应设置UID=1000，GID=1001

可以在compose文件中添加环境变量，也可以在/app/config/.env文件中增加，.env文件的格式如下：
```
TZ=Asia/Shanghai
```
一行一个变量，=前后不能有空格

.env文件的优先级大于系统环境变量，但是.env中的环境变量只对QMediaSync生效，对系统环境无效

## 端口说明

- **12333**: HTTP 服务端口
- **12332**: HTTPS 服务端口
- **8095**: Emby代理接口，http协议
- **8094**: Emby代理接口，https协议

## 版本标签

- `latest` - 最新发布版本
- `v1.0.0` - 具体版本号（对应 GitHub Release）
