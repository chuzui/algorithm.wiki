### Pods

k8s 中以 Pod 为基本单元进行调度，单个 Pod 中包含一个或多个紧密相关的容器，它们共享 IPC，网络和 Linux namespace

一个简单的 pod 描述文件

```
apiVersion: v1
kind: Pod
metadata:
  name: kubia
spec:
  containers:
  - image: luksa/kubia
    name: kubia
    ports:
    - containerPort: 8080
      protocol: TCP

```

### Network

All pods in a Kubernetes cluster reside in a single flat, shared, network-address space (shown in figure 3.2), which means every pod can access every other pod at the other pod’s IP address. No NAT (Network Address Translation) gateways exist between them. 

### Namespace

Namespace 是对一组资源和对象的抽象集合,比如可以用来将系统内部的对象划分为不同的项目组或用户组。常见的 pod, service, replication controller 和 deployment 等都是属于某一个 namespace 的(默认是default),而 node,persistent volume,namespace 等资源则不属于任何 namespace。

创建 namespace

```
apiVersion: v1
kind: Namespace
metadata:
  name: custom-namespace

```

指定 namespace
```
apiVersion: v1
kind: Pod
metadata:
  name: kubia-manual
  namespace: custom-namespace
spec:
  containers:
  - image: luksa/kubia
    name: kubia
    ports:
    - containerPort: 8080
      protocol: TCP

```

### ReplicationControllers

用来保证容器应用的副本数始终保持在用户定义的副本数，新版本中被 ReplicaSet 替代

样例见 https://github.com/luksa/kubernetes-in-action/blob/master/Chapter04/kubia-rc.yaml

### DaemonSet

保证每个 Node 运行一个指定的 Pod 实例，例如 k8s 自带的 kube-proxy，或者日志收集，系统监控之类的服务.


### Service

因为 Pod 的调度是动态的，并且可能有多个实例提供相同的服务，Service 可以为 Pods 提供统一的入口，实现服务发现和负载均衡。

![service.](./static/img/)



