# V2Ray 在配置文件中实现 WebSocket + TLS 传输协议 + 个人博客
安装宝塔  
* Centos安装命令：  
 `yum install -y wget && wget -O install.sh http://download.bt.cn/install/install_6.0.sh && sh install.sh`  
* Ubuntu/Deepin安装命令：  
`wget -O install.sh http://download.bt.cn/install/install-ubuntu_6.0.sh && sudo bash install.sh`  
* Debian安装命令：  
`wget -O install.sh http://download.bt.cn/install/install-ubuntu_6.0.sh && bash install.sh`  
### 添加站点网址需要与v2ray的的网站一样,添加SSL证书，打开强制HTTSL  
* 安装V2ray  
`bash <(curl -s -L https://git.io/v2ray.sh)`  
### v2ray的网址需要与宝塔添加的网址一样，TLS自动配置选择N（不能自动配置TLS）  
### 使用 Nginx 实现 TLS
* 在网站的配置里面增加一个server 

[详细内容](https://github.com/yygtboy/-v2ray/blob/master/%E5%AE%9D%E5%A1%94%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)
### 放行v2ray端口
## [233详细说明](https://233v2.com/post/3/)
