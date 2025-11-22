### 注意事项
1. 下面输入的emby地址无所谓公网内网，只要能访问到emby即可(你甚至能代理一台公网的emby)
2. strm设置中的直链地址需要可以被emby访问到，一般都是局域网地址

### 使用步骤

- 打开项目前台：http://qmediasync_ip.12333
- 进入 系统设置 - Emby外
- 输入你的emby的地址，格式：http://your_emby_ip:your_emby_port
   - 例如http://192.168.1.1:8096

- 重启容器或进程

## HTTP
- 浏览器打开http://qmediasync_ip:8095

## HTTPS
- 将证书文件放入config文件夹
  - 证书文件：
    - server.crt  包含fullchain的证书文件
    - server.key  证书私钥
  - config文件夹
    - docker部署的话，指的是容器内的/app/config，宿主机上指对应的映射的目录
    - 非docker部署的话，指QMEDIASYNC.exe同级的config目录
- 重启容器或进程
- 浏览器打开https://qmediasync_ip:8094