# docker
https://www.docker.com/
Docker 是一个开源的应用容器引擎，让开发者可以打包他们的应用以及依赖包到一个可移植的镜像中，然后发布到任何流行的 Linux或Windows 机器上，也可以实现虚拟化。容器是完全使用沙箱机制，相互之间不会有任何接口。
![](https://upload-images.jianshu.io/upload_images/6943526-fe63b07a3d5fa35a.png?imageMogr2/auto-orient/strip|imageView2/2/w/689/format/webp)
## docker 的好处
（1）简化配置，构建一次后打包后就可以用作测试环境，也可以用作生产环境或与预生产环境，可以省去很多测试环节。比如一台服务器可以进行测试多个版本的测试，不用等待。
（2）可以解决开发人员部署环境的困难，好比如一个刚来的新同事安装环境可能需要半天时间，但要是直接运行一个已经配好的容器的话就方便多了。
（3）应用隔离，服务器整合，一个服务器可以用docker部署多套业务，并且隔离性很高（除了虚拟机）。
（4）对于开发来说部署好之后到处运行便于开发调试。
（5）可以减少资源的利用，和虚拟机比较省去了很多不必要的资源，损失的隔离性其他的有点足以弥补啦。
（6）对与运维来说，可以快速的进行扩容，减少原利用率
（7）每个小的服务都可以进行集群，docker对资源的利用比较小，可以在一台服务器启动多台，相比其他产品对服务器的I/O使用上要多例如(启动storm)。
（8）可以多平台部署
![](https://img2018.cnblogs.com/blog/450977/201905/450977-20190512115951746-136143052.png)

SHELL指令允许覆盖用于shell形式的命令的默认shell 。Linux上的默认shell是["/bin/sh", “-c”]，
/bin/bash -l -c
-l Make bash act as if it had been invoked as a login shell
-c If the -c option is present, then commands are read from string.


