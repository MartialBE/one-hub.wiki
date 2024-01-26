## 部署

### Docker 部署

以下是使用 Docker 进行部署的命令：

#### 使用 SQLite

```shell
docker run -d -p 3000:3000 \
  --name one-api \
  --restart always \
  -e TZ=Asia/Shanghai \
  -v /home/ubuntu/data/one-api:/data \
  ghcr.io/martialbe/one-api
```

#### 使用 MySQL

在 SQLite 的基础上，添加 `-e SQL_DSN="root:123456@tcp(localhost:3306)/oneapi"`。请根据实际情况修改数据库连接参数。

```shell
docker run -d -p 3000:3000 \
  --name one-api \
  --restart always \
  -e TZ=Asia/Shanghai \
  -e SQL_DSN="root:123456@tcp(localhost:3306)/oneapi" \
  -v /home/ubuntu/data/one-api:/data \
  ghcr.io/martialbe/one-api

```

#### 使用 PostgreSQL

```shell
docker run -d -p 3000:3000 \
  --name one-api \
  --restart always \
  -e TZ=Asia/Shanghai \
  -e SQL_DSN="postgres://postgres:123456@localhost:5432/oneapi" \
  -v /home/ubuntu/data/one-api:/data \
  ghcr.io/martialbe/one-api
```

**注意：**

- `-p 3000:3000` 中的第一个 `3000` 是宿主机的端口，可以根据需要进行修改。
- 数据和日志将会保存在宿主机的 `/home/ubuntu/data/one-api` 目录，请确保该目录存在且具有写入权限，或者更改为合适的目录。
- 如果启动失败，请添加 `--privileged=true`，具体参考 [issue #482](https://github.com/songquanpeng/one-api/issues/482)。
- 如果你的并发量较大，**务必**设置 `SQL_DSN`。

部署完毕后，访问 `http://localhost:3000` 即可。

### 使用 Docker Compose 进行部署

> 注意：虽然启动方式有所不同，但参数设置保持不变。具体的参数设置请参考基于 Docker 部署部分。

以下是使用 Docker Compose 进行部署的步骤：

1. 首先，我们将使用 MySQL 数据库。数据将被存储在 `./data/mysql` 文件夹内。你可以通过运行以下命令来启动服务：

```shell
docker-compose up -d
```

2. 启动服务后，你可以通过运行以下命令来查看部署状态：

```shell
docker-compose ps
```

请确保所有的服务都已经成功启动，并且状态为 'Up'。

### 手动部署

以下是手动部署的步骤：

1. **获取源码**：从 [GitHub Releases](https://github.com/MartialBE/one-api/releases/latest) 下载最新的可执行文件，或者直接从源码编译。如果你选择编译源码，可以使用以下命令：

   ```shell
   git clone https://github.com/MartialBE/one-api.git
   ```

2. **构建前端**：进入前端代码目录，安装依赖并构建：

   ```shell
   cd one-api/web
   npm install
   npm run build
   ```

3. **构建后端**：返回到项目根目录，下载 Go 依赖并构建：

   ```shell
   cd ..
   go mod download
   go build -ldflags "-s -w" -o one-api
   ```

4. **运行应用**：为构建的应用添加执行权限，并运行：

   ```shell
   chmod u+x one-api
   ./one-api --port 3000 --log-dir ./logs
   ```

5. **访问应用**：在浏览器中访问 [http://localhost:3000/](http://localhost:3000/) 并登录。初始账号用户名为 `root`，密码为 `123456`。

请确保在执行以上步骤时，你的环境已经安装了必要的工具，如 Git、Node.js、npm 和 Go。

### 多机部署

1. 所有服务器 `SESSION_SECRET` 设置一样的值。
2. 必须设置 `SQL_DSN`，使用 MySQL 数据库而非 SQLite，所有服务器连接同一个数据库。
3. 所有从服务器必须设置 `NODE_TYPE` 为 `slave`，不设置则默认为主服务器。
4. 设置 `SYNC_FREQUENCY` 后服务器将定期从数据库同步配置，在使用远程数据库的情况下，推荐设置该项并启用 Redis，无论主从。
5. 从服务器可以选择设置 `FRONTEND_BASE_URL`，以重定向页面请求到主服务器。
6. 从服务器上**分别**装好 Redis，设置好 `REDIS_CONN_STRING`，这样可以做到在缓存未过期的情况下数据库零访问，可以减少延迟。
7. 如果主服务器访问数据库延迟也比较高，则也需要启用 Redis，并设置 `SYNC_FREQUENCY`，以定期从数据库同步配置。

环境变量的具体使用方法详见[环境变量](https://github.com/MartialBE/one-api/wiki/Environment)。
