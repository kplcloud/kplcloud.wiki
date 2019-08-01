# 安装kpaas

```
$ git clone github.com/nsini/kplcloud.git
```

## Docker

```
$ docker pull kpaas
```

## kubernetes

基础服务安装: [install.md](README.md)

若您的其他服务都已经准备好了，可以直接执行以下命令在kubernetes上进行部署开普勒云平台。

```
$ kubectl apply -f install/kubernetes/kpaas/configmap.yaml
$ kubectl apply -f install/kubernetes/kpaas/deployment.yaml
$ kubectl apply -f install/kubernetes/kpaas/service.yaml
$ kubectl apply -f install/kubernetes/kpaas/ingress.yaml
```

