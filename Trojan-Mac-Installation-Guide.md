# Trojan Mac Installation Guide
## Install trojan
首先电脑要有brew包管理器
Install homebrew and run commands
```
brew tap trojan-gfw/homebrew-trojan
brew install trojan
```
Then edit config file of trojan
```
$ vim /usr/local/opt/trojan/etc/trojan/config.json
```
Replace the following in config.json
```
{
    "run_type": "client",
    "local_addr": "127.0.0.1",
    "local_port": 1080,
    "remote_addr": "yourdomain.com",
    "remote_port": 443,
    "password": [
        "yourpassword"
    ],
    "log_level": 1,
    "ssl": {
        "verify": true,
        "verify_hostname": true,
        "cert": "",
        "cipher": "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA:RSA-AES128-GCM-SHA256:RSA-AES256-GCM-SHA384:RSA-AES128-SHA:RSA-AES256-SHA:RSA-3DES-EDE-SHA",
        "cipher_tls13":"TLS_AES_128_GCM_SHA256:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_256_GCM_SHA384",
        "sni": "",
        "alpn": [
            "h2",
            "http/1.1"
        ],
        "reuse_session": true,
        "session_ticket": false,
        "curves": ""
    },
    "tcp": {
        "no_delay": true,
        "keep_alive": true,
        "reuse_port": false,
        "fast_open": false,
        "fast_open_qlen": 20
    }
}
```
Use ```brew services``` to launch at login.
或者可以直接在命令行敲```trojan```运行

## Configure browser proxy
这部分需要在Chrome配置代理。
1. 下载Chrome代理插件switchyOmega
[SwitchyOmega](https://github.com/GetALittleRough/BUPT-UAV/projects/1)
2. 安装下载好的插件
[安装教程](http://www.cnplugins.com/zhuanti/newinstall.html)
注意要提前在Extension界面打开Developer Mode
3. 配置SwitchyOmega
首先创建配置
![Create Profile](https://github.com/GetALittleRough/pic/blob/master/createProfile.jpg)
对该配置进行设置
<p align="center">
  <img src="https://github.com/GetALittleRough/pic/blob/master/setupProxy.jpg" width="100%">
</p>
添加自动代理，功能为仅仅绕过大陆不能访问的网址
<p align="center">
  <img src="https://github.com/GetALittleRough/pic/blob/master/addAutoSwitch.jpg" width="100%">
</p>
添加好进行配置：
![Configure auto profile](https://github.com/GetALittleRough/pic/blob/master/configureAutoProfile.jpg)
图中出现的Url：
```
https://github.com/gfwlist/gfwlist/blob/master/gfwlist.txt
```
最后在浏览器中选择这个auto profile
![Choose auto profile](https://github.com/GetALittleRough/pic/blob/master/config.jpg)