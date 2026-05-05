# 容器间文件共享模式

Docker 是一种流行的容器化工具，用于打包和提供软件应用程序，并附带一个包含运行所需一切的文件系统。Docker 容器是短暂的，这意味着它们可以运行到容器中发出的命令完成为止。在某些情况下，应用程序需要访问数据、共享数据，或者在容器删除后持久化数据。通常，Docker 镜像不适合用于数据库、网站的用户生成内容以及应用程序为执行所需处理而必须访问的日志文件。Docker 卷提供了迫切需要的持久数据访问。在某些时候，需要将生产就绪的应用程序文件从构建容器复制到宿主机。有两种方法可以实现这一点：

*   使用 `docker cp`
*   使用 `bind-mount volumes`

Matthias Noback ([`matthiasnoback.nl/2017/04/docker-build-patterns/`](https://matthiasnoback.nl/2017/04/docker-build-patterns/)) 对这两种方法都提供了描述以及易于理解的示例。

