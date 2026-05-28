# 服务发现模式

## 背景与挑战

微服务必须找到一种或多种合适的微服务，以启动某种对话，从而实现已确定的业务功能。众所周知，存在多种服务发现机制、服务注册中心和存储库。在传统的 Web 服务世界中，我们曾使用 `WSDL` 和 `UDDI` 进行服务接口、发现和启动。在更早的时代，我们也尝试过 `RPC`、`RMI`、`CORBA`、`EJB`、`Jini` 等技术。在最近一段时间，`RESTful` 服务交互已成为建立服务连接和实现服务功能的最常见方式。

然而，微服务具有显著的不同之处，它们更加动态、多样、灵活且数量众多。此外，服务主要运行在虚拟机和容器中。虚拟化和容器化环境具有动态特性，能够提供虚拟化资源和工作负载的实时迁移能力。

## API网关与服务注册中心

API 网关是一种合适的解决方案，用于让服务能够发现其他服务以进行通信并完成业务功能。服务注册中心则包含所有参与和贡献服务的必要信息，例如位置、主机、端口等。这种机制有助于大幅减少试图调用其他服务的网络跳数。

## 企业级服务发现：集群负载均衡器

对于企业级服务，连接通常通过集群负载均衡器进行。负载均衡器的位置是预定义和确定的。服务将请求发送到负载均衡器，负载均衡器再查询服务注册中心（该注册中心可能内置于负载均衡器中）。然后，负载均衡器将服务请求和查询转发到特定服务的可用实例。

## 容器编排平台中的服务发现

流行的集群解决方案，例如 `Kubernetes`（[`github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/services.md`](https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/services.md)）和 `Marathon`（[`mesosphere.github.io/marathon/docs/service-discovery-load-balancing.html`](https://mesosphere.github.io/marathon/docs/service-discovery-load-balancing.html)），会在每个主机上运行一个代理。该代理实际上充当了服务端发现路由器/负载均衡器。为了访问某个服务，客户端服务使用分配给该服务的端口连接到本地代理。然后，代理将请求转发到集群中某处运行的服务实例。路由器、`应用交付控制器`（`ADC`）、负载均衡器和其他网络解决方案模块在云等大规模 IT 环境中均可使用。