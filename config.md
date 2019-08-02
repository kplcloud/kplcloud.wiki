# app.cfg 配置文件解析

## [server] 应用配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| http_static | 静态文件路径 | ./static/ |
| http_proxy | 代理服务地址 | 如果您的环境是隔离的，又需要访问外网的话就填写 |
| logs_path | 日志文件目录 | 如果填写由会输出日志文件到指定目录  填不输出文件 |
| upload_path | 上传文件的路径 | 如果需要持久化请配置pvc |
| domain | 网站域名 | https://kplcloud.nsini.com |
| login_type | 登陆的类型 | 1. ldap 需要在下面的 [ldap] 填写相关的ldap地址及配置信息  2. email 邮箱登陆 |
| consul_kv | 是否启用consul作为配置中心,并可在该平台进行kv的操作 | false |
| app_key | 用作加密解密使用的key |  |
| session_timeout | 登陆超时的时间 | 7200 单位秒 |
| kibana_url | kibana 地址 |  |
| transfer_url | tracing 地址 |  |
| grafana_url | grafana地址 |  |
| heapster_url | heapster地址 | k8s的cpu、内存等监控数据从这里拿 http://heapster.kube-system |
| prometheus_url | prometheus地址 | 其他监控数据获取源 |
| docker_repo | 您的镜像仓库地址 | 例如: hub.docker.com |
| service_mesh | 是否启用servicemesh功能 | 目前兼容istio |
| domain_suffix | 生成的ingress的后缀 | 例如: .kpaas.nsini.com |


## [cors] 跨域设置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| allow | 是否允许跨域请求 | false |
| origin | 允许跨域的地址 | 不能直接写 "*" |
| methods | 允许跨域的方法 |  |
| headers | 允许跨域的header头信息 |  |

## [mysql] mysql配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| mysql_host | 数据库地址 | mysql |
| mysql_port | 数据库端口 | 3306 |
| mysql_user | 数据库用户名 |  |
| mysql_password | 数据库密码 |  |
| mysql_database | 数据库名 | kplcloud |
| mysql_debug | 是否开启debug信息 | false |

## [redis] redis配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| redis_drive | redis驱动 | 1. cluster: 若为该值, 则访问redis集群;  2. single: 若为该值, 则访问单点redis服务 |
| redis_hosts | redis地址 | redis IP 地址, 若redis_drive为cluster,则redis_hosts需要多个IP用";"隔开例如 redis-0:6379;redis-1:6379;redis-2:6379 |
| mysql_user | redis连接用户名 |  |
| redis_password | redis库密码 |  |
| redis_db | redisDB | 0 |

~~## [kubernetes] 配置~~ 

## [jenkins] jenkins配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| host | jenkins地址 | 如: http://jenkins:8080 |
| token | 连接jenkins的token |  |
| user | 构建的用户 | 执行相关jenkins任务的用户 |
| credentials_id | 安全token | 访问jenkins的凭据, 可以在jenkins的 credentials->system->domain进行配置或创建 |

## [consul] consul配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| consul_token | consul acl token |  |
| consul_addr | consul地址 | 如: consul:8500 |

## [amqp] RabbitMq配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| url | 地址 | 如: amqp://kplcloud:kplcloud@rabbitmq:5672/kplcloud |
| exchange | consul地址 | 如: direct |
| exchange_type |  | 如: kplcloud-exchange |
| routing_key |  | 如: kplcloud |

## [git] git 仓库配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| git_type | git仓库类型 | 1. gitlab: 使用内部自建的gitlab gitlab的版本需要支持v3 api,如果不支持 您可以自己行加载应用的package  2. github: 使用公共的github |
| git_addr | 连不知gitlab或github的API地址 | 如: https://gitlab.com 或 https://gitlab.com |
| token | 连接gitlab或github的token | 访问相关git的token 需要所有项目的clone权限 |
| client_id | consul地址 | 如: github-api 如果使用的是github 由需要用这个在https://github.com/settings/developers上查找|

## [email] 邮箱配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| smtp_user | 发送邮箱 |  |
| smtp_password | 密码 | |
| smtp_host | 服务端smtp 地址 | |

> 邮箱使用的是公司邮箱，有相应用API的,把src/email/client:EmailInterface 实现一遍就好

## [ldap] LDAP配置


| 字段 | 备注 | 其他  |
| --- | --- | --- |
| ldap_host | ldap地址 |  |
| ldap_port | ldap端口 | |
| ldap_base |  | |
| ldap_sseSSL | 是否ssl | |
| ldap_bindDN |  | |
| ldap_bind_password | 绑定密码 |  |
| ldap_user_filter | 过滤用户 | (userPrincipalName=%s) |
| ldap_group_filter | 过滤组 | (&(objectCategory=Group)) |
| ldap_attr | 需要返回的字段 | name;email |

## [wechat] 微信相关配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| app_id | |  |
| app_secret | | |
| token |  | |
| encoding_aes_key |  | |

## [msg] 消息推送配置

| 字段 | 备注 | 其他  |
| --- | --- | --- |
| alarm_default_email | 系统告警默认发送的人员 | solacowa@gmail.com;i@lattecake.com |
