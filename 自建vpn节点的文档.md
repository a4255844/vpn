# Xray VLESS Reality 一键部署流程（从生成密钥到客户端连接）

> 目标：VPS 部署 Xray VLESS + Reality + TCP + Vision，Windows v2rayN
> 连接。

------------------------------------------------------------------------

## 1. 安装 Xray

安装 Xray 后确认：

``` bash
systemctl status xray
```

配置文件：

``` bash
/usr/local/etc/xray/config.json
```

------------------------------------------------------------------------

## 2. 生成 Reality 密钥  生成 Short ID
Reality
执行：

``` bash
xray x25519
```
Short ID
``` bash
openssl rand -hex 8
```
保存：

-   Private key → VPS 配置
-   Public key → 客户端 v2rayN
-   shortIds → VPS 配置 & 客户端 v2rayN

------------------------------------------------------------------------

## 3. 生成 UUID

执行：

``` bash
xray uuid
```

保存 UUID。

------------------------------------------------------------------------

## 4. 写入 VPS 配置

编辑：
privateKey， shortIds 请自行替换为真实的value
``` bash
nano /usr/local/etc/xray/config.json
```

配置：

``` json
{
  "log": {
    "loglevel": "warning"
  },

  "inbounds": [
    {
      "port": 443,
      "protocol": "vless",

      "settings": {
        "clients": [
          {
            "id": "UUID",
            "flow": "xtls-rprx-vision"
          }
        ],
        "decryption": "none"
      },

      "streamSettings": {
        "network": "tcp",
        "security": "reality",

        "realitySettings": {
          "show": false,
          "dest": "www.cloudflare.com:443",
          "xver": 0,

          "serverNames": [
            "www.cloudflare.com"
          ],

          "privateKey": "你的PrivateKey",

          "shortIds": [
            "你的16位shortId"
          ]
        }
      }
    }
  ],

  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ]
}
```

注意：

必须有：

``` json
"outbounds"
```

否则会出现：

    default outbound handler not exist

------------------------------------------------------------------------

## 5. 重启 Xray

``` bash
systemctl restart xray
```

检查：

``` bash
systemctl status xray
```

------------------------------------------------------------------------

## 6. 检查端口

``` bash
ss -lntp | grep :443
```

应该看到：

    LISTEN *:443 xray

------------------------------------------------------------------------

## 7. Windows v2rayN 新建节点

参数：

    协议:
    VLESS

    地址:
    VPS公网IP

    端口:
    443

    UUID:
    服务器生成UUID

    流控:
    xtls-rprx-vision

    传输:
    TCP

    安全:
    Reality

    SNI:
    www.cloudflare.com

    Public Key:
    服务器生成的Public key

    Short ID:
    服务器shortIds

    Fingerprint:
    chrome

------------------------------------------------------------------------

## 8. 测试

VPS查看日志：

``` bash
journalctl -u xray -f
```

成功时看到：

    proxy/vless/inbound:
    received request for tcp:www.google.com:443

------------------------------------------------------------------------

## 9. 设置 Windows 代理

v2rayN：

打开：

    系统代理

选择：

    自动配置系统代理

浏览器访问测试。

------------------------------------------------------------------------

## 10. 备份成功配置

VPS：

``` bash
cp /usr/local/etc/xray/config.json /root/xray-working-config.json
```

恢复：

``` bash
cp /root/xray-working-config.json /usr/local/etc/xray/config.json
systemctl restart xray
```

------------------------------------------------------------------------

## 常用排错

查看服务：

``` bash
systemctl status xray
```

实时日志：

``` bash
journalctl -u xray -f
```

检查配置：

``` bash
cat /usr/local/etc/xray/config.json
```

检查端口：

``` bash
ss -lntp | grep :443
```
