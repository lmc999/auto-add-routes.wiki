## 介绍
“基于TypeScript实现的Tun2Shadowsocks. 目前可用于Windows平台.”
node-tap是sstap停止开发后的替代品，与sstap相比，可以实现Fullcone NAT。同时可以分别代理tcp和udp。更多用法请自行到项目地址查看。

[项目地址](https://github.com/Srar/node-tap)

node-tap是一款全局代理工具，如果只需要打游戏的话全局代理会产生不必要的额外流量。因此可以配合本项目使用达到“大陆白名单”的效果。

### 使用方法
1.下载[node-sstap.rar](https://raw.githubusercontent.com/lmc999/auto-add-routes/master/node-tap/node-sstap.rar)

2.解压压缩包里的文件与目录到node-sstap根目录

3.修改start.bat里面的信息为你自己的

4.双击star.bat

5.结束游戏后双击stop.bat，一定要通过stop.bat停止node-tap不然写进去路由表的ip不会自动删除（除非重启）

--dns 127.0.0.1 --skipdns ture 这两个参数必须保留否则无法使用overture