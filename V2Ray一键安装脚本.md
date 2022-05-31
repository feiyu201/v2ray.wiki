支持V2Ray传输协议，WebSocket + TLSHTTP/2，Shadowsocks，动态端口，集成BBR等。

前言
V2Ray 官网：https://www.v2ray.com/

V2Ray 是一个在 Shadowsocks 之后非常好用的代理软件，但是由于 V2Ray 的配置略复杂，GUI 客户端并不完美，所以 V2Ray 并像 Shadowsocks 在科学界流行
如此流行。小白萌新，更需要一个好用的一键安装脚本……所以，这个
脚本是为了方便像我这种小白萌新出现的V2Ray，配置V2Ray。希望对你有所帮助^_^

如果你是毫无经验的小白教程，教程：[V2Ray V2Ray V2Ray请看详细图](https://github.com/feiyu201/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B)

更新日志
2018-01-28
第一个完善版本发布…
2018-5-2
支持HTTP/2…懒得发一个版本就在这里写一下
2018-5-26
支持Socks5…
2019-1-5
v3版本，更好用了。新年快乐！

这是一个提示
如果你担心IP被买个[搬瓦工啊，我的袜子](https://justmysocks.xyz/buy-justmysocks/)先合着用着就可以，被墙换了IP，担心IP被墙自动换了！我的袜子是瓦工出品的！并且代理服务，质量可靠，优质 CN2 GIA 线路，支持监听，放心无忧。

温馨提示
我很喜欢这个
名字的源代码：[https : ](https://github.com/feiyu201/v2ray)//github.com/233/v2 .

功能特点
支持V2Ray大多数传输协议
支持 WebSocket + TLS / HTTP/2
支持动态端口（WebSocket + TLS，Socks5， HTTP/2除外）
支持屏蔽广告
支持配置Shadowsocks
支持下载客户端配置文件（不用Xshell也可以下载）
客户端配置文件同时支持 SOCKS 和 HTTP
支持生成V2Ray配置二维码链接（仅适用部分客户端码链接）
支持生成V2Ray配置信息链接
支持生成Shadowsocks配置二维码链接
支持修改V2Ray传输协议
支持修改V2Ray端口
支持修改动态港口
支持修改用户ID
支持修改 TLS 域名
支持修改Shadowsocks端口
支持修改Shadowsocks密码
支持修改 Shadowsocks 加密协议
自动启用 BBR 优化（如果内核支持）
集成任选安装 BBR (by teddysun.com)
集成任选安装 锐速 (by moeclub.org)
一键查看运行状态/查看配置信息启动/停止/重启/更新/卸载/等...
人性化目标&应用安装&搭载应用

哈哈..我故意要写够23条的。说着当然，脚本肯定有如上所说的功能。

安装或卸载
温馨提醒，此脚本保护的网站不友好！

要求：Ubuntu 16+ / Debian 8+ / CentOS 7+ 系统
推荐使用 Debian 9 系统，脚本会自动启用 BBR 优化。
备注：不推荐使用 Debian 8 系统，因为 Caddy 可能会出现一些使用其妙名的问题
我们推荐[瓦工VPS](https://on.affpass.com/go/bwg)稳定，，针对中国线路码最优化，担心跑路服务好，并搬动支持。
在这里可以找到[ 用户移动瓦工VPS ](https://233vps.com/post/bandwagonhost-plans/)，优惠在这里：[ 搬瓦工VPS优惠](https://233vps.com/post/bandwagonhost-coupon-code/)
使用下面输入命令安装或卸载

bash <(curl -s -L https://git.io/v2ray.sh)
如果提示 curl: command not found ，那是因为你的 VPS 没安装 curl
ubuntu/debian 系统安装 curl 方法: apt-get update -y && apt-get install curl -y
centos 系统安装 curl 方法:yum update -y && yum install curl -y
好 curl 之后安装安装脚本了

备注：安装完成后，输入v2ray即可管理 V2Ray如果你的系统不支持此脚本，请尝试更换
系统

下面是这个脚本的一些截图

安装选项

安装 V2Ray
配置Shadowsocks

配置Shadowsocks
安装完成

V2Ray 安装完成
管理面板

V2Ray 管理面板
Telegram 专用代理
如果你在使用 Telegram 的话，你可以配置一个 Telegram 的专用，这样来，在某个代理的情况下你就不会再打开一个软件了。可以配置 TG 专用代理 配置 Telegram
MTProtov2ray tg

配置Telegram MTProto
Telegram MTProto 配置信息

Telegram MTProto 配置信息
快速管理
v2ray info查看 V2Ray 配置信息
v2ray config修改 V2Ray 配置生成修改 V2Ray
v2ray link配置文件链接
v2ray infolink启动生成 V2Ray 配置信息
v2ray qr生成 V2Ray 配置二维码链接
v2ray ssShadowsocks 配置
v2ray ssinfo查看 Shadowsocks 配置信息
v2ray ssqr生成 Shadowsocks 配置二维码链接
v2ray status查看 V2Ray 运行状态
v2ray startV2Ray
v2ray stop停止 V2Ray
v2ray restart重新启动 V2Ray
v2ray logV2Ray运行日志
v2ray update更新 V2Ray
v2ray update.sh更新 V2Ray 管理
v2ray uninstall卸载 V2Ray

配置文件路径
V2Ray配置文件路径：/etc/v2ray/config.json
Caddy配置文件路径：/etc/caddy/Caddyfile脚本
配置文件路径：/etc/v2ray/233blog_v2ray_backup.conf

，请不要修改脚本配置文件，免得出错
。
，再出错，再卸载，再重装，重复到自己不再想折腾为止。

WS+TLS / HTTP2
如果你使用了这两个协议，那么就先使用脚本自带的 Caddy
怎么用，不建议直接去 Caddy 的配置：/etc/cad/Caddyfile
如果你需要配置其他网站相关的更改，不需要网站的把文件放到 /etc/caddy/sites 下的这个配置文件进程中，然后脚本会默认生成目录下的所有配置文件
。配置文件放置在 /etc/caddy/sites 下，完成全部不需要去更改 /etc/caddyfile
重新启动 Caddy 进程：service caddy restart

Caddy 相关插件
本脚本集成了 Caddy，自己不集成任何 Caddy 插件，如果你需要安装但添加了 Caddy 插件，你可以使用官方的 Caddy 安装脚本来一键安装。
的集成的 Caddy 的安装路径，跟 Caddy 官方的安装所以可以直接安装，不会有任何问题

举个例子，安装http.filebrowser插件的Caddy，执行如下命令即可

curl https://getcaddy.com | bash -s personal http.filebrowser
你可以在https://caddyserver.com/download找到 Caddy 更多插件和安装命令。

备注
VRay 显示端口为2333，HTTP 端口显示为6666
可能出现 VRay 的客户端或不同的配置文件，但不同位置的 VRay 已在此客户端的不同配置文件中显示了不同的配置信息，请针对客户端的配置号。

反馈问题
请先有关于：[V2Ray一键安装脚本疑问集合](https://233v2.com/post/10/)
Telegram：[ https ](https://t.me/blog233): //t.me/233关于
Github反馈：[ https](https://github.com/233boy/v2ray/issues)
://github.com/233boy/v2ray/issues关于有什么问题，请自行到V2Ray 官方反馈。
目前只支持配置 V2Ray 账号…一个 Shadowsocks 账号。。不支持 SSR。
使用大厂的 VPS，请自行在组（防火墙）开放和 UDP 协议（​​如果你国际要使用 mKCP传输协议）

备份
为了避免因不可抗拒的原因造成本人主动删除脚本，所以建议使用本脚本 Fork 一份
备份：[ https](https://github.com/feiyu201/v2ray/fork)
: //githubcom/233boy/v2ray/fork 安装，确保你已经 Fork 了，将233boy 修改成你的 Github 用户名

git clone https://github.com/233boy/v2ray -b master
cd v2ray
chmod +x install.sh
./install.sh local
如果提示自己 git 命令不可用，那就安装咯，不会啊我也不知道啊。

及时更新脚本
确保你能脚本不愉快地使用，请注意使用v2ray update.sh命令来更新管理。
所以建议有空就检查一下脚本更新情况。

关注脚本最新动态
本人会在本[Telegram 频道发布关注](https://t.me/tg2333)[Telegram](https://t.me/blog233)最新动态相关，如果你的话，可以
加入。当然啦，你也可以来吹水。

资助 V2Ray
如果你觉得 V2Ray 用得很好，可以解决你的某些问题，请考虑[ 资助 V2Ray 发展 ](https://www.v2ray.com/chapter_00/02_donate.html)。

感谢
V2Ray：[ https://www.v2ray.com/](https://www.v2ray.com/)

版权
此脚本使用 GPL v3 协议共享。

分享
如果觉得剧本好用，记得分享给你的其他小伙伴哦~

其他

不违反国家法律经典，否则后果自负！