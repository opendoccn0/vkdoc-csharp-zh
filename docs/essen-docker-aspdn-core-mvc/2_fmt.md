# 二、基本 Docker 快速参考

当您开始在自己的 ASP.NET Core MVC 项目中使用 Docker 时，可能很难记住如何执行常见的任务。本章提供了 Docker 基本功能的快速参考，以及本书中解释这些功能如何工作并演示其用法的章节的参考。

## Docker 映像快速参考

映像是创建容器的模板。您在基础映像的基础上进行构建，为您的项目提供一个起点，从 Docker Hub 等存储库中获取基础映像，并使用 Docker 文件对其进行定制。映像和 Docker 文件在第[章第 4](4.html) 节中描述。

用于部署 ASP.NET Core 应用的 Docker 映像不包含。NET Core 编译器，这意味着您必须使用`dotnet publish`命令创建一个目录，其中包含编译后的代码和运行应用所需的所有支持文件。打开一个新的命令提示符，并在项目文件夹中运行以下命令:

```cs
dotnet publish --framework netcoreapp1.1 --configuration Release --output dist
```

该命令将应用发布到一个名为`dist`的文件夹中，可以使用 Docker 文件中的`COPY`命令将该文件夹合并到映像中。使用`docker build`命令处理 Docker 文件以创建映像。

```cs
docker build . -t apress/exampleapp -f Dockerfile
```

第一个参数是一个句点，表示当前的工作目录，它设置执行 Docker 文件中命令的上下文目录。`-t`参数指定映像的名称，`-f`参数指定 Docker 文件。表 [2-1](#Tab1) 列出了处理映像的基本命令。

表 2-1。

Essential Commands for Working with Images

| 命令 | 描述 |
| --- | --- |
| `docker build` | 这个命令处理一个 Docker 文件并创建一个映像。 |
| `docker images` | 此命令列出本地系统上可用的映像。`-q`参数返回唯一 id 的列表，可以与`docker rmi`命令一起使用来删除所有映像。 |
| `docker pull` | 此命令从存储库中下载映像。 |
| `docker push` | 此命令将映像发布到存储库。您可能需要使用`docker login`命令对存储库进行认证。 |
| `docker tag` | 此命令用于将名称与映像相关联。 |
| `docker rmi` | 此命令从本地系统中删除映像。`-f`参数可用于移除存在容器的映像。 |

表 [2-2](#Tab2) 列出了用于 ASP.NET Core MVC 项目的基本 Docker 映像和本书中的示例。

表 2-2。

The Essential Docker Images for ASP.NET Core MVC Projects

| 映像 | 描述 |
| --- | --- |
| `microsoft/aspnetcore:1.1.1` | 这个 Linux 映像包含 1.1.1 版的。NET 核心运行时和 ASP.NET Core 包。该映像用于部署应用。 |
| `microsoft/dotnet:1.1.1-runtime-nanoserver` | 此 Windows 映像包含 1.1.1 版的。NET 核心运行时。此映像用于将应用部署到 Windows Server。 |
| `microsoft/aspnetcore-build:1.1.1` | 这个 Linux 映像包含 1.1.1 版的 the.NET Core 软件开发工具包。它用于在容器中创建开发环境。 |
| `mysql:8.0.0` | 这个 Linux 映像包含 MySQL 数据库服务器的版本 8。 |
| `haproxy:1.7.0` | 这个映像包含 HAProxy 服务器，它可以用作负载平衡器。 |
| `dockercloud/haproxy:1.2.1` | 这个映像包含 HAProxy 服务器，配置为自动响应容器的启动和停止。 |

映像是使用 Docker 文件创建的，Docker 文件包含一系列命令，这些命令描述了将使用映像创建的容器。表 [2-3](#Tab3) 描述了本书中使用的基本 Docker 文件命令。

表 2-3。

The Essential Docker File Commands

| 命令 | 描述 |
| --- | --- |
| `FROM` | 此命令指定基础映像。对于 ASP.NET Core MVC 项目，该命令通常用于选择`microsoft/aspnetcore:1.1.1`(用于部署)或`microsoft/aspnetcore-build:1.1.1`(用于开发)映像。 |
| `WORKDIR` | 该命令更改 Docker 文件中后续命令的工作目录。 |
| `COPY` | 该命令添加文件，使它们成为从映像创建的容器的文件系统的一部分。 |
| `RUN` | 该命令在处理 Docker 文件时执行一个命令。它通常用于下载要包含在映像中的附加文件，或者运行配置现有文件的命令。 |
| `EXPOSE` | 该命令公开一个端口，以便从映像创建的容器可以接收网络请求。 |
| `ENV` | 该命令定义了用于配置从映像创建的容器的环境变量。 |
| `VOLUME` | 该命令表示应该使用 Docker 卷来提供特定目录的内容。 |
| `ENTRYPOINT` | 该命令指定将在从映像创建的容器中运行的应用。 |

## 码头容器快速参考

容器是从映像创建的，用于独立执行应用。单个映像可用于创建多个并排运行的容器，这就是应用扩展以应对大型工作负载的方式。您可以使用自定义映像或来自 Docker Hub 等公共存储库的预构建映像来创建容器。容器在第 [4](4.html) 章中描述，并在整本书中使用。

使用`docker create`命令创建容器，如下所示:

```cs
docker create -p 3000:80 --name exampleApp3000 apress/exampleapp
```

一旦创建了容器，就可以使用`docker start`命令启动它。

```cs
docker start exampleApp3000
```

您可以使用`docker run`命令一步创建并启动一个容器。

```cs
docker run -p 3000:80 --name exampleApp4000 apress/exampleapp
```

这些命令的参数用于配置容器，这允许以不同的方式配置从同一映像创建的容器。表 [2-4](#Tab4) 描述了这些命令的基本参数。

表 2-4。

Essential Arguments for the docker create and docker run Commands

| 争吵 | 描述 |
| --- | --- |
| `-e, --env` | 此参数设置一个环境变量。 |
| `--name` | 该参数为容器指定一个名称。 |
| `--network` | 此参数将容器连接到软件定义的网络。 |
| `-p, --publish` | 该参数将主机操作系统端口映射到容器内部的一个端口。 |
| `--rm` | 这个参数告诉 Docker 在容器停止时移除它。 |
| `-v, --volume` | 此参数用于配置一个卷，该卷将为容器文件系统中的一个目录提供内容。 |

表 [2-5](#Tab5) 列出了使用容器的基本命令。

表 2-5。

Essential Commands for Working with Containers

| 命令 | 描述 |
| --- | --- |
| `docker create` | 这个命令创建一个新的容器。 |
| `docker start` | 这个命令启动一个容器。 |
| `docker run` | 该命令在一个步骤中创建和启动一个容器。 |
| `docker stop` | 这个命令停止一个容器。 |
| `docker rm` | 此命令删除容器。 |
| `docker ps` | 该命令列出了本地系统上的容器。`-a`参数包括停止的容器。`-q`参数返回一个惟一 id 的列表，可以使用`docker start`、`docker stop`和`docker rm`命令对多个容器进行操作。 |
| `docker logs` | 这个命令检查容器生成的输出。 |
| `docker exec` | 此命令执行容器中的命令或启动交互式会话。 |

## Docker 卷快速参考

# Docker 卷、网络与 Compose 快速参考

卷允许数据文件存储在容器之外，这意味着当容器被删除或更新时，它们不会被删除。第5章对卷进行了描述。

使用 Dockerfile 中的 `VOLUME` 命令定义卷，如下所示：

```cs
...
VOLUME /var/lib/mysql
...
```

这告诉 Docker，`/var/lib/mysql` 文件夹中的文件应该存储在一个卷中。这仅在配置容器时创建并应用命名卷时有用。使用 `docker volume create` 命令创建卷，如下所示：

```cs
docker volume create --name productdata
```

`--name` 参数用于指定卷的名称，然后与 `docker create` 或 `docker run` 命令的 `-v` 参数一起使用，如下所示：

```cs
docker run --name mysql -v productdata:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=mysecret -e bind-address=0.0.0.0 mysql:8.0.0
```

这个命令来自第5章，告诉 Docker `productdata` 卷将用于提供容器文件系统中 `/var/lib/mysql` 目录的内容。移除容器不会移除卷，这意味着在 `/var/lib/mysql` 目录中创建的任何文件都不会被删除，从而允许用户操作的结果被永久存储。

表 2-6 列出了使用卷的基本命令。

**表 2-6。Essential Commands for Working with Volumes**

| 命令 | 描述 |
| --- | --- |
| `docker volume create` | 此命令创建一个新卷。 |
| `docker volume ls` | 此命令列出了已创建的卷。`-q` 参数返回唯一 id 的列表，可以使用 `docker volume rm` 命令删除多个卷。 |
| `docker volume rm` | 此命令删除一个或多个卷。 |

## Docker 软件定义网络快速参考

软件定义的网络用于将容器连接在一起，使用 Docker 创建和管理的网络。第5章描述了软件定义网络。

使用 `docker network create` 命令创建软件定义的网络，如下所示：

```cs
docker network create backend
```

该命令创建一个名为 `backend` 的软件定义网络。可以使用 `docker create` 或 `docker start` 命令的 `--network` 参数将容器连接到网络，如下所示：

```cs
docker run -d --name mysql -v productdata:/var/lib/mysql --network=backend -e MYSQL_ROOT_PASSWORD=mysecret -e bind-address=0.0.0.0 mysql:8.0.0
```

容器也可以使用 `docker network connect` 命令连接到软件定义的网络，如下所示：

```cs
docker network connect frontend productapp1
```

该命令将名为 `productapp1` 的容器连接到名为 `frontend` 的软件定义网络。

表 2-7 列出了使用软件定义网络的基本命令。

**表 2-7。Essential Commands for Working with Software-Defined Networks**

| 命令 | 描述 |
| --- | --- |
| `docker network create` | 此命令创建一个新的软件定义的网络。 |
| `docker network connect` | 此命令将容器连接到软件定义的网络。 |
| `docker network ls` | 该命令列出了已经创建的软件定义的网络，包括 Docker 自动使用的网络。`-q` 参数返回唯一 id 的列表，可以使用 `docker network rm` 命令删除多个网络。 |
| `docker network rm` | 此命令删除软件定义的网络。Docker 创建了一些无法删除的内置网络。 |

## Docker Compose 快速参考

Docker Compose 用于描述需要多个容器、卷和软件定义的网络的复杂应用。应用的描述使用 YAML 格式写在一个合成文件中。第6章介绍了 Docker Compose 和合成文件，其中包括以下合成文件示例：

```cs
version: "3"

volumes:
  productdata:

networks:
  frontend:
  backend:

services:

  mysql:
    image: "mysql:8.0.0"
    volumes:
      - productdata:/var/lib/mysql
    networks:
      - backend
    environment:
      - MYSQL_ROOT_PASSWORD=mysecret
      - bind-address=0.0.0.0

  dbinit:
    build:
      context: .
      dockerfile: Dockerfile
    networks:
      - backend
    environment:
      - INITDB=true
      - DBHOST=mysql
    depends_on:
      - mysql

  mvc:
    build:
      context: .
      dockerfile: Dockerfile
    networks:
      - backend
      - frontend
    environment:
      - DBHOST=mysql
    depends_on:
      - mysql
```

此合成文件描述了一个包含三个服务（服务是创建容器的描述）、两个软件定义的网络和一个卷的应用。为了快速参考，表 2-8 描述了这个示例合成文件中的配置关键字。

**表 2-8。Essential Configuration Keywords Used in Compose Files**

| 关键字 | 描述 |
| --- | --- |
| `version` | 此关键字指定合成文件模式的版本。在撰写本文时，最新版本是第 3 版。 |
| `volume` | 该关键字用于列出合成文件中定义的容器所使用的卷。 |
| `networks` | 该关键字用于列出合成文件中定义的容器所使用的网络。相同的关键字用于列出各个容器将连接到的网络。 |
| `services` | 该关键字用于表示合成文件中描述容器的部分。 |
| `image` | 该关键字用于指定应该用于创建容器的映像。 |
| `build` | 该关键字用于表示指定如何创建容器映像的部分。 |
| `context` | 该关键字指定为容器构建映像时将使用的上下文目录。 |
| `dockerfile` | 该关键字指定为容器构建映像时将使用的 Dockerfile。 |
| `environment` | 该关键字用于定义将应用于容器的环境变量。 |
| `depends_on` | 该关键字用于指定服务之间的依赖关系。Docker 无法洞察容器中的应用何时准备好，因此必须采取额外的步骤来控制应用的启动顺序（如第6章所述）。 |

Dockerfile 使用如下的 `docker-compose build` 命令进行处理：

```cs
docker-compose -f docker-compose.yml build
```

使用 `docker-compose up` 命令创建并启动合成文件中的容器、网络和卷。

```cs
docker-compose up
```

表 2-9 列出了使用合成文件的基本命令。

**表 2-9。Essential Commands for Docker Compose**

| 命令 | 描述 |
| --- | --- |
| `docker-compose build` | 此命令处理合成文件的内容，并创建它所包含的服务所需的映像。 |
| `docker-compose up` | 该命令创建在合成文件中定义的容器、网络和卷，并启动容器。 |
| `docker-compose stop` | 该命令停止从合成文件中的服务创建的容器。容器、网络和卷留在原处，以便可以再次启动。 |

| `docker-compose down` | 该命令停止从合成文件中的服务创建的容器，并将它们与网络和卷一起删除。 |
| `docker-compose scale` | 此命令更改为服务运行的容器数量。 |
| `docker-compose ps` | 该命令列出了为合成文件中定义的服务创建的容器。 |

## Docker Swarm 快速参考

Docker 群是运行容器的服务器集群。有运行容器的 worker 节点和确定在各个节点上运行哪些容器并确保为每个服务运行正确数量的容器的 manager 节点。当容器或节点出现故障时，群集会自动尝试恢复。第 [7](7.html) 章描述了 Docker 群。

通过在管理节点上运行以下命令来创建群:

```cs
docker swarm init
```

该命令的输出包括设置工作节点的指令，这些工作节点是使用`docker swarm join`命令配置的。

服务可以手动创建，也可以使用合成文件进行描述。下面是一个组合文件的例子，它包括部署到一个群的指令，摘自第 7 章:

```cs
version: "3"

volumes:
  productdata:

networks:
  backend:

services:

  mysql:
    image: "mysql:8.0.0"
    volumes:
      - productdata:/var/lib/mysql
    networks:
      - backend
    environment:
      - MYSQL_ROOT_PASSWORD=mysecret
      - bind-address=0.0.0.0
    deploy:

        replicas: 1

        placement:

            constraints:

            - node.hostname == dbhost

  mvc:
    image: "apress/exampleapp:swarm-1.0"
    networks:
      - backend
    environment:
      - DBHOST=mysql
    ports:
      - 3000:80
    deploy:

        replicas: 5

        placement:

            constraints:

            - node.labels.type == mvc
```

`deploy`关键字表示用于将服务部署到群中的配置部分。表 [2-10](#Tab10) 描述了合成文件中使用的关键字。

### 表 2-10。The Docker Compose Keywords for Swarms

| 关键字 | 描述 |
| --- | --- |
| `replicas` | 此设置指定一项服务需要多少个容器实例。 |
| `placement` | 这个配置部分为服务配置容器的位置。 |
| `constraints` | 该设置指定了在群中定位容器的约束。 |

使用组合文件描述的应用是使用`docker stack deploy`命令部署的，如下所示:

```cs
docker stack deploy --compose-file docker-compose-swarm.yml exampleapp
```

该命令的最后一个参数用作前缀，应用于在 swarm 中创建的容器、网络和卷的名称。

表 [2-11](#Tab11) 列出了使用 Docker 群组的基本命令。

### 表 2-11。Essential Commands for Docker Swarms

| 命令 | 描述 |
| --- | --- |
| `docker swarm init` | 该命令在管理器节点上运行，以创建一个群。 |
| `docker swarm join` | 该命令在工作节点上运行，以加入一个群。 |
| `docker node ls` | 该命令显示群中节点的列表。 |
| `docker node update` | 这个命令改变群中一个节点的配置。 |
| `docker service create` | 该命令手动启动群上的新服务。 |
| `docker service update` | 这个命令改变运行在集群上的服务的配置。 |
| `docker service scale` | 该命令更改为特定服务运行的容器数量。 |
| `docker service ls` | 这个命令列出了运行在集群上的服务。 |
| `docker service ps` | 该命令列出了为特定服务运行的容器。 |
| `docker service rm` | 这个命令从群中删除一个服务。 |
| `docker stack deploy` | 这个命令将一个在 compose 文件中描述的应用部署到 swarm。 |
| `docker stack rm` | 这个命令从群中删除一个组合文件中描述的服务。 |

## 摘要

本章提供了本书其余部分描述的 Docker 特性的快速参考。在下一章中，我将向您展示如何使用 Docker 进行设置，并创建将在本书其余部分使用的示例项目。