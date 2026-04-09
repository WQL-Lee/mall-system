# Mall-Admin 服务启动文档

## 项目概述

Mall-Admin 是 mall 电商系统的后台管理服务，提供商品管理、用户管理、订单管理等核心功能。

## 技术栈

- **框架**: Spring Boot 2.7.5
- **Java版本**: JDK 8
- **数据库**: MySQL 5.7
- **缓存**: Redis 7
- **构建工具**: Maven 3.x
- **容器化**: Docker

## 启动方式

### 方式一：本地直接运行（推荐用于开发调试）

#### 前提条件

1. 已安装 JDK 8
2. 已安装 Maven 3.x
3. 已启动 MySQL 和 Redis 服务

#### 启动命令

```bash
# 进入项目目录
cd mall-admin

# 方式1：直接运行（使用开发环境配置）
mvn spring-boot:run

# 方式2：跳过测试并运行
mvn clean spring-boot:run -DskipTests

# 方式3：指定JVM参数运行
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xms512m -Xmx1024m"

# 方式4：启用调试模式
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"
```

#### 访问地址

- **应用主页**: http://localhost:8080
- **API文档**: http://localhost:8080/swagger-ui/
- **健康检查**: http://localhost:8080/actuator/health

### 方式二：使用 JAR 包运行

#### 构建 JAR 包

```bash
# 清理并打包
cd mall-admin
mvn clean package -DskipTests

# 查看生成的JAR包
ls -la target/mall-admin-*.jar
```

#### 运行 JAR 包

```bash
# 基本运行
java -jar target/mall-admin-1.0-SNAPSHOT.jar

# 指定配置文件运行
java -jar target/mall-admin-1.0-SNAPSHOT.jar --spring.profiles.active=prod

# 指定JVM参数运行
java -Xms512m -Xmx1024m -jar target/mall-admin-1.0-SNAPSHOT.jar

# 后台运行并记录日志
nohup java -jar target/mall-admin-1.0-SNAPSHOT.jar > admin.log 2>&1 &
```

### 方式三：使用 Docker 运行（推荐用于生产环境）

#### 前提条件

1. 已安装 Docker
2. 已安装 Docker Compose
3. 已启动 MySQL 和 Redis 服务

#### 构建 Docker 镜像

```bash
# 进入 mall-admin 目录
cd mall-admin

# 构建Docker镜像
mvn clean package docker:build -DskipTests

# 查看构建的镜像
docker images | grep mall-admin
```

#### 单独运行 Docker 容器

```bash
# 基本运行（不推荐，需要手动配置数据库连接）
docker run -d -p 8080:8080 --name mall-admin mall/mall-admin:1.0-SNAPSHOT

# 指定环境变量运行
docker run -d \
  -p 8080:8080 \
  --name mall-admin \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/mall?useUnicode=true&characterEncoding=utf-8 \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=root \
  -e SPRING_REDIS_HOST=redis \
  mall/mall-admin:1.0-SNAPSHOT

# 挂载日志目录
docker run -d \
  -p 8080:8080 \
  --name mall-admin \
  -v /home/lwq/mydata/app/mall-admin/logs:/var/logs \
  -e SPRING_PROFILES_ACTIVE=prod \
  mall/mall-admin:1.0-SNAPSHOT
```

#### 使用 Docker Compose 运行（推荐）

```bash
# 进入docker配置目录
cd document/docker

# 启动所有依赖服务和应用
docker-compose -f docker-compose-env.yml -f docker-compose-app.yml up -d

# 只启动mall-admin服务
docker-compose -f docker-compose-app.yml up -d mall-admin

# 查看服务状态
docker-compose -f docker-compose-app.yml ps

# 查看日志
docker-compose -f docker-compose-app.yml logs -f mall-admin

# 停止服务
docker-compose -f docker-compose-app.yml down
```

#### 使用修正版 Docker Compose 文件

```bash
# 使用修正版的配置文件（解决挂载问题）
docker-compose -f docker-compose-env-final.yml -f docker-compose-app-final.yml up -d
```

## 配置文件说明

### 开发环境配置 (application-dev.yml)

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mall?useUnicode=true&characterEncoding=utf-8
    username: root
    password: root
  redis:
    host: localhost
    port: 6379
```

### 生产环境配置 (application-prod.yml)

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://mysql:3306/mall?useUnicode=true&characterEncoding=utf-8
    username: root
    password: root
  redis:
    host: redis
    port: 6379
```

## 环境变量配置

| 环境变量 | 说明 | 默认值 |
|---------|------|--------|
| `SPRING_PROFILES_ACTIVE` | Spring激活的配置文件 | `dev` |
| `SPRING_DATASOURCE_URL` | 数据库连接URL | - |
| `SPRING_DATASOURCE_USERNAME` | 数据库用户名 | `root` |
| `SPRING_DATASOURCE_PASSWORD` | 数据库密码 | `root` |
| `SPRING_REDIS_HOST` | Redis主机地址 | `localhost` |
| `SPRING_REDIS_PORT` | Redis端口 | `6379` |

## 健康检查与监控

### 健康检查接口

```bash
# 检查应用健康状态
curl http://localhost:8080/actuator/health

# 检查详细信息
curl http://localhost:8080/actuator/health | jq .

# 检查应用信息
curl http://localhost:8080/actuator/info
```

### Docker 容器健康检查

```bash
# 检查容器状态
docker ps | grep mall-admin

# 检查容器日志
docker logs mall-admin

# 检查容器资源使用
docker stats mall-admin

# 进入容器内部
docker exec -it mall-admin bash
```

## 常见问题解决

### 端口冲突

```bash
# 检查端口占用
netstat -tlnp | grep 8080

# 杀死占用端口的进程
kill -9 <PID>

# 使用其他端口启动
java -jar mall-admin-1.0-SNAPSHOT.jar --server.port=8081
```

### 数据库连接失败

1. 确保 MySQL 服务已启动
2. 检查数据库连接配置
3. 确保数据库已创建

```bash
# 检查MySQL服务状态
docker ps | grep mysql

# 创建数据库
docker exec mysql mysql -uroot -proot -e "CREATE DATABASE IF NOT EXISTS mall CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

### Redis连接失败

```bash
# 检查Redis服务状态
docker ps | grep redis

# 测试Redis连接
docker exec redis redis-cli ping
```

### Docker构建失败

1. **网络问题** - 配置国内镜像源
2. **基础镜像不存在** - 使用本地已有的镜像
3. **权限问题** - 确保有足够的权限

```bash
# 检查Docker镜像源配置
cat /etc/docker/daemon.json

# 使用本地镜像构建
# 修改pom.xml中的<from>配置为本地已有镜像
```

## 日志查看

### 应用日志

```bash
# 查看Spring Boot应用日志
# 本地运行时查看控制台输出

# Docker容器日志
docker logs mall-admin

# 实时查看日志
docker logs -f mall-admin

# 查看最后100行日志
docker logs --tail=100 mall-admin
```

### 日志文件位置

- **本地运行**: 控制台输出
- **Docker运行**: `/var/logs/` 目录（需挂载）
- **JAR包运行**: 当前目录下的 `nohup.out` 或指定日志文件

## 性能调优

### JVM参数优化

```bash
# 生产环境推荐配置
java -Xms1g -Xmx2g \
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=200 \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/logs/ \
  -jar mall-admin-1.0-SNAPSHOT.jar
```

### Docker资源限制

```bash
# 限制容器资源使用
docker run -d \
  --memory=2g \
  --cpus=2 \
  -p 8080:8080 \
  --name mall-admin \
  mall/mall-admin:1.0-SNAPSHOT
```

## 安全配置

### 生产环境安全建议

1. **修改默认密码** - 不要使用默认的数据库密码
2. **配置HTTPS** - 生产环境启用HTTPS
3. **限制访问** - 配置防火墙规则
4. **定期备份** - 数据库和配置文件定期备份

```bash
# 示例：使用强密码启动
docker run -d \
  -e SPRING_DATASOURCE_PASSWORD=YourStrongPassword123 \
  -p 8080:8080 \
  mall/mall-admin:1.0-SNAPSHOT
```

## 联系与支持

如有问题，请查看：
- 项目文档: `README.md`
- API文档: `http://localhost:8080/swagger-ui/`
- 日志文件: `/var/logs/`
- GitHub Issues: 提交问题描述和错误日志

---

**版本**: 1.0
**更新时间**: 2026-04-08
**适用版本**: mall-admin 1.0-SNAPSHOT