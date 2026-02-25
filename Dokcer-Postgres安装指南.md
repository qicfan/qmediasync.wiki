使用Docker Compose安装
```yaml
services:
  postgres:
    image: postgres:15  # 可以使用 13, 14, 15, 16 等版本
    container_name: postgres
    environment:
      POSTGRES_DB: postgres      # 默认数据库名
      POSTGRES_USER: postgres        # 默认用户名
      POSTGRES_PASSWORD: 123123 # 密码（生产环境要改为强密码）
    ports:
      - 5432:5432                # 主机端口:容器端口
    volumes:
      - ./data:/var/lib/postgresql/data  # 数据持久化
    restart: unless-stopped        # 自动重启
    network_mode: "bridge"
```

添加compose然后构建就会创建postgres容器，这时候数据库就已经可以用了，接下来安装QMediaSync，docker为例：
- 安装过程参考其他安装文章
- 首次安装如图选择：

<img width="300" alt="image" src="https://github.com/user-attachments/assets/20634cc3-f7cc-4ee3-9028-50fe5ae4bafb" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/45044cc9-a125-459d-afaa-bbf14ce9b232" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/8655e796-b0d3-43bc-9e5a-5dae9bfd1465" />

- 点击“保存配置”
- 重启QMediaSync或者容器
- 重新进入web管理后台
