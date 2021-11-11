## docker部署独立服务

### mysql 

```
docker run --name mysql-app -d -p 3306:3306 --network vhr-app mysql:5.7
```
### redis

```
docker run --name redis-app -d -p 6379:6379 --network vhr-app --network-alias redis redis:latest
```

### rabbitmq

```
docker run --name rabbit-app -d -p 15672:15672 -p 5672:5672 --network vhr-app --network-alias rabbitmq rabbitmq:3-management
```
## 部署后端服务

```
cd vhr
```

### 邮件服务器

```
docker build -t mailserver:1.0 -f .\Dockerfile.mailserver .
```

```
docker run --name mailservertest -p 8082:8082 --network vhr-app --network-alias mailserver -e rabbitmq_host=rabbitmq -e redis_host=redis mailserver:1.0
```
### 后端服务

```
docker build -t vhrserver:1.0 -f .\Dockerfile.vhrserver .
```

```
docker run --name vhrservertest -p 8081:8081 --network vhr-app --network-alias vhrserver -e redis_host=redis -e rabbitmq_host=rabbitmq -e mysql_host=mysql vhrserver:1.0
```

## 前端项目

```
cd vuehr
docker build -f .\Dockerfile -t vuehr:1.0 .
docker run -it --name vuehr-app -p 8080:80 --network vhr-app -e mailserverhost=mailservertest -e vhrserverhost=vhrservertest vuehr:1.0
```
## 本地启动

访问 http://localhost:8080/index.html
