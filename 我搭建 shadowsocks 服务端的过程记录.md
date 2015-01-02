# 我搭建 shadowsocks 服务端的过程记录

以前我经常使用 Goagent，但因为众所周知的原因，Google 的服务在中国基本难以访问。所以我一直在寻求一种更简单易用的上网途径。尤其在手机上，我使用的是安卓系统手机，经过试用，最终我锁定在 shadowsocks 上。

使用 shadowsocks 最关键的是要有一个可用的服务端。所以首先让我们先来创建和设置一个服务端程序。

## 创建与设置 shadowsocks 服务端

### 购买VPS服务器

+ 通过在网上搜索，我最终确定使用 [搬瓦工][1] 的VPS。
    - 它的母公司是it7.net，从2004年就开始建站。目前搬瓦工(bandwagonhost)后台可自由切换数据中心，可建立数据快照，服务器全部使用纯SSD硬盘，30天退款保障。可靠性值得相信。
    - 我选择的版本是 shadowsocks-libev，在 64M VPS 上足够支持个人使用。而如果需要多人共享建议使用 128M VPS 型号。
        > 64M 内存 / 1.5G SSD硬盘 / G口 每月100G流量 / 年付3.99美元。（实际给出的配置是：72M 内存 16Mswap 2G SSD硬盘）[购买链接][2]  
        > 128M 内存 / 3G SSD硬盘 / G口 每月300G流量 / 年付5.99美元。（实际给出的配置,148M内存 36Mswap 4G SSD硬盘） [购买链接][3]
    - 选择服务器地址的时候注意选择Phoenix, ArizonaLos Angeles(bandwagonhost新增了洛杉矶节点，但是实际使用效果不如亚利桑那)，大家都知道，美国西海岸的服务器对国内是最快的，西海岸的城市主要有凤凰城，旧金山，西雅图，洛杉矶。
    - 支付方式：信用卡或 paypal
    - **注册时国籍要填中国，系统会根据ip判断国别，不一致的话订单会被取消。**
    - 可以点击 [这里][9] 浏览图文教程

+ 搬瓦工 bandwagonhost VPS 新手使用教程
    - 登入kiwiVM控制面板
        * 买好搬瓦工 vps 之后，一般会在开通邮件里给出登陆的地址及账号密码，登陆至后台，选择菜单 Services-->My Services 选项卡，点击kiwiVM control panel，进入后台管理界面。
    - 重装系统
        * 首先在Main Controls找到Actions，并点击stop
        * 然后点击Install new OS，重装系统，这里以debian-6.0-x86为例，选中，点击reload，开始重装，很快就会重装好。
    - 获取VPS远程登录信息
        * 这里需要记录vps的ip地址和SSH端口以及系统密码方便我们后面使用Putty远程管理vps。ip地址及SSH端口在Main Control里可以找到。系统密码可以在管理后台中点击Root Password Modification，系统会生成一串密码，记录下该密码。
        * 远程修改Linux系统VPS服务器Root用户密码。先使用初始密码登录VPS，windows系统可以使用Putty工具，登录成功后，在命令行输入“passwd root”后按回车键，命令行为提示你输入新密码，输入两次后回车即可更改密码。
    - 可以点击 [这里][4] 浏览图文教程

+ 搭建 shadowsocks 服务端
    - 一切准备就绪，现在可以开始搭建服务端程序了。
    - 如果PC使用windows系统，请先下载好 [Putty][5] 工具，使用方法比较简单，请自行在网上搜索。
    - 登入VPS命令行后，输入用户名：root，再输入密码后就能够看到 root@** #，这里就可以开始输入命令了。与 Windows 不同，在这里输入密码时不会有任何显示，输入完成直接回车即可。
    - 依次执行以下两条命令即可：
            wget http://tennfyfile.qiniudn.com/debian_shadowsocks_tennfy.sh
            bash debian_shadowsocks_tennfy.sh
    - 安装过程中会提示：
            input server_port(default is 8989, low number is suggested):
            # 这里设置的是服务器端口，建议小于1000,，直接输入数字并回车即可。
    - 紧接着需要设置密码：
            input password:
    - 输入后回车即可，这里会明文显示。执行完成后，终端窗口会显示以下信息：
            Congratulations, shadowsocks-libev install completed!
            Your Server IP: xxx.xxx.xxx.xxx
            Your Server Port: 8989
            Your Password: passwd
            Your Local Port: 1080
            Your Encryption Method:aes-256-cfb
    - 到这里服务器端就配置完成了，别忘记保留以上信息备查。

+ 客户端的使用
    1. windows客户端： [shadowsocks-gui][6]
    2. 安卓 android 客户端： [shadowsocks on google play][7]
    3. ios 客户端： [shadowsocks on itunes][8]
    4. [更多客户端][10]

最后，如果你觉得自己搭建shadowsocks服务端太麻烦，也可以直接购买付费shadowsocks账号，价格也不贵，关键是图个方便。这里我给出两个付费shadowsocks账号的网站，大家也可以自行在网上搜索。

1. [ShadowCheap][11]，杰出的服务提供方，致力于优质网络加速服务。
2. [archsocks][12]，ArchSocks是SOCKS代理服务，能让你畅游真正的国际互联网络，流畅使用各个国外优秀网站。

[1]: <https://bandwagonhost.com/> (bandwagonhost)
[2]: <https://bandwagonhost.com/cart.php?a=confproduct&i=0> (bandwagonhost64)
[3]: <https://bandwagonhost.com/cart.php?a=confproduct&i=2> (bandwagonhost128)
[4]: <http://www.tennfy.com/2020.html> (搬瓦工bandwagonhost vps新手使用教程)
[5]: <http://www.putty.org/> (Putty)
[6]: <http://sourceforge.net/projects/shadowsocksgui/> (shadowsocks-gui)
[7]: <https://play.google.com/store/apps/details?id=com.github.shadowsocks&hl=en> (shadowsocks on google play)
[8]: <https://itunes.apple.com/us/app/shadowsocks/id665729974> (shadowsocks on itunes)
[9]: <http://www.tennfy.com/1347.html> (搬瓦工bandwagonhost最低年付 $3.99)
[10]: <http://shadowsocks.org/en/download/clients.html> (shadowsocks clients)
[11]: <https://www.shadowcheap.info/> (shadowcheap)
[12]: <http://www.archsocks.com/> (archsocks)
