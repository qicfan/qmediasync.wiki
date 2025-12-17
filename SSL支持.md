## SSL支持
将server.crt和server.key放入/app/config目录（这是容器内目录，要放到对应的宿主机目录内）
server.crt要包含完整证书链，如果用acme.sh，则参考如下命令
```bash
acme.sh --install-cert -d your_domain \
--cert-file      /mnt/docker/qmediasync/config/server.cert  \
--key-file       /mnt/docker/qmediasync/config/server.key  \
--fullchain-file /mnt/docker/qmediasync/config/server.crt \
```
上面的/mnt/docker/qmediasync/config替换为你docker配置中的目录
然后https监听在12332端口，http服务监听在12333端口
STRM设置-STRM直连地址 建议依然使用12333的http服务，因为不对外所以兼容性更高
目前证书变更后不会热更新，请手动重启容器或服务

如果证书放置好，除了qmediasync的https端口12332会监听外，emby 302的https端口8094也会监听，通过8094访问就是https协议的emby（后台被代理的emby不需要启动https)