# 原理
dfs是基于swoole和inotify实现的分布式文件同步服务器框架，他借助于inotify实现实时对文件及其目录进行监控，基于swoole的事件驱动读取inotify的事件来做相应的逻辑处理，dfs框架的服务一旦启动，他会通过redis获取远程服务器在线列表然后自身启动客户端来连接远程服务器，每一个服务器都有一个服务端和多个客户端，这样每台服务器都能互通互联了，并且支持热拔，一旦服务器不提供服务了都会触发别的服务器跟其断开连接实现高可用！
# 流程图
![](https://github.com/qieangel2013/zys/blob/master/public/images/jgs.png)
