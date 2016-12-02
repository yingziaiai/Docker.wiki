1. docker是什么？
http://www.csdn.net/article/2014-12-15/2823143-Docker-image
Docker是基于Go语言开发，通过分层镜像标准化和内核虚拟化技术，使得应用开发者和运维工程师可以以统一的方式跨平台发布应用。镜像是Docker最核心的技术之一，也是应用发布的标准格式。 
通过分层镜像标准化和内核虚拟化技术，Docker使得应用开发者和运维工程师可以以统一的方式跨平台发布应用，并且以几乎没有额外开销的情况下提供资源隔离的应用运行环境

Docker镜像命名解析
镜像是Docker最核心的技术之一，也是应用发布的标准格式。无论你是用docker pull image，或者是在Dockerfile里面写FROM image，从Docker官方Registry下载镜像应该是Docker操作里面最频繁的动作之一了。那么在我们执行docker pull image时背后到底发生了什么呢？在回答这个问题前，我们需要先了解下docker镜像是如何命名的，这也是Docker里面比较容易令人混淆的一块概念：Registry，Repository, Tag and Image。
下面是在本地机器运行docker images的输出结果：

我们可以发现我们常说的“ubuntu”镜像其实不是一个镜像名称，而是代表了一个名为ubuntu的Repository，同时在这个Repository下面有一系列打了tag的Image，Image的标记是一个GUID，为了方便也可以通过Repository:tag来引用。

那么Registry又是什么呢？Registry存储镜像数据，并且提供拉取和上传镜像的功能。Registry中镜像是通过Repository来组织的，而每个Repository又包含了若干个Image。

2. docker中几个重要概念？
http://www.docker.org.cn/docker/71.html
3. docker几大组件及架构？
仓库， 镜像，容器
3. docker应用场景？
http://www.docker.org.cn/docker/70.html
Docker从根本层面改变应用程序开发的四种方式
http://developer.51cto.com/art/201409/451950.htm

Docker解决了三大现存问题。

Docker让开发者可以打包他们的应用以及依赖包到一个可移植的容器中，然后发布到任何流行的 Linux 机器上，便可以实现虚拟化。

4. docker实施方案？
http://blog.csdn.net/ownfire/article/details/45872645
https://my.oschina.net/kernalsky/blog/539302
http://blog.csdn.net/xu470438000/article/details/50512442
http://tashan10.com/yong-dockerda-jian-hadoopwei-fen-bu-shi-ji-qun/
http://www.open-open.com/lib/view/open1431167379507.html
http://www.tuicool.com/articles/NrA7bqi
http://cloud.51cto.com/art/201412/462001.htm
http://www.cnblogs.com/Leo_wl/p/5035437.html
6. docker使用
其中最重要的部分就是镜像的制作，目前有3种方法
6.1 修改镜像；
6.2 使用模板；
http://www.cnblogs.com/fengrenzw/p/3522179.html
6.3 写dockerfile

7. shared links
http://www.dataguru.cn/forum.php?mod=viewthread&tid=359469



