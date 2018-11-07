1. [[在路由器上安装 Entware|在华硕梅林固件（Asuswrt Merlin）路由器上安装 Entware]]。

2. 安装 ss-server：

```console
$ opkg install shadowsocks-libev-ss-server
```

3. 在 U 盘目录下创建 shadowsocks 文件夹：

```console
$ mkdir /tmp/mnt/sda1/shadowsocks/
```

4. 创建 ss-server 配置文件：

```console
$ nano /tmp/mnt/sda1/shadowsocks/ss-server.json
```

保存以下配置内容（酌情修改）：

```
{
    "server":"0.0.0.0",
    "server_port":8443,
    "password":"密码",
    "timeout":300,
    "method":"rc4-md5",
    "fast_open": false,
    "mode": "tcp_and_udp"
}
```

5. 启动 ss-server：

```console
$ /opt/bin/ss-server -c /tmp/mnt/sda1/shadowsocks/ss-server.json -f /tmp/mnt/sda1/shadowsocks/ss-server.pid
```

6. 添加 ss-server 启动命令到路由器 services-start 启动脚本中：

```console
$ nano /jffs/scripts/services-start
```

添加以下内容：

```
# ss-server
/opt/bin/ss-server -c /tmp/mnt/sda1/shadowsocks/ss-server.json -f /tmp/mnt/sda1/shadowsocks/ss-server.pid
```

给 services-start 添加运行权限：

```console
$ chmod a+rx /jffs/scripts/services-start
```

7. 路由器防火墙打开 ss-server 端口：

```console
$ nano /jffs/scripts/firewall-start
```

添加以下内容：

```
# Open ports for ss-server
iptables -I INPUT -p tcp --dport 8443 -j ACCEPT
iptables -I INPUT -p udp --dport 8443 -j ACCEPT
```

给 firewall-start 添加运行权限：

```console
$ chmod a+rx /jffs/scripts/firewall-start
```

8. 重启防火墙：

```console
$ service restart_firewall
```
