# Caddy 定制镜像与部署示例

为 Caddy 2 构建带第三方插件的 Docker 镜像，并通过 GitHub Actions 发布到 GitHub Container Registry（GHCR）。仓库提供 Web 入口和 TCP 四层代理的部署示例，不包含业务应用或数据库服务。

## 镜像与插件

| 镜像 | 插件 | 用途 |
| --- | --- | --- |
| `ghcr.io/ghostlou1043/caddy-web` | `caddy-dns/cloudflare`、`WeidiDeng/caddy-cloudflare-ip`、`fvbommel/caddy-combine-ip-ranges`、`fvbommel/caddy-dns-ip-range`、`mholt/caddy-ratelimit` | HTTPS 网站、HTTP 反向代理、Cloudflare 可信代理网段、IP 范围组合与 DNS IP 范围、请求限流 |
| `ghcr.io/ghostlou1043/caddy-db` | `caddy-dns/cloudflare`、`mholt/caddy-l4` | TCP/UDP 四层代理，例如数据库连接转发 |

- 两种镜像均通过 `caddy:2-builder` 和 `xcaddy` 编译，再复制到 `caddy:2-alpine` 运行镜像。
- **DB 镜像不是数据库**，也不会自动配置数据库认证或加密。
- 插件编译进镜像不等于功能自动启用，必须通过 Caddy 配置启用。
- Web 镜像没有 `caddy-l4`；DB 镜像没有 Web 版的限流及 IP 范围插件。

## 文件结构

```text
.
├── .github/workflows/build.yml       # 多架构镜像构建与发布
├── .env.example                     # 环境变量模板，不含真实凭据
├── .gitignore                       # 忽略凭据、运行配置和持久化数据
├── Dockerfile.web                   # Web 镜像
├── Dockerfile.db                    # 四层代理镜像
├── docker-compose.yml              # Web 部署
├── docker-compose.db.example.yml   # 可选 TCP 代理部署
└── examples/
    ├── Caddyfile.web                # 直接访问：DNS 验证 HTTPS + 限流
    ├── Caddyfile.cloudflare         # 经 Cloudflare 代理：真实客户端 IP + 限流
    └── caddy-l4.json                # TCP 转发配置
```

## Web 快速开始

### 1. 前置条件

- 已安装 Docker Engine / Docker Desktop 和 Docker Compose v2，并启动 Docker 引擎。
- 一个由 Cloudflare 托管 DNS 的域名，以及该域名的 API Token。
- Token 至少具有 **Zone / Zone / Read** 和 **Zone / DNS / Edit** 权限，资源范围仅授权需要管理的 Zone。
- 域名的 A/AAAA 记录指向入口服务器，或经 Cloudflare 代理指向入口；防火墙允许所需流量。
- `80/TCP`、`443/TCP` 未被其他程序占用；`443/UDP` 用于 HTTP/3，可按网络策略开放。

本示例使用 DNS-01 申请证书：证书验证依赖 Cloudflare API 和 DNS，并不依赖端口 80。用户访问网站仍需要可达的 HTTPS 入口；端口 80 用于 HTTP 到 HTTPS 的自动重定向。

### 2. 准备本地配置

Linux / macOS：

```bash
cp .env.example .env
mkdir -p caddy/data caddy/config
cp examples/Caddyfile.web caddy/Caddyfile
```

Windows PowerShell：

```powershell
Copy-Item .env.example .env
New-Item -ItemType Directory -Force caddy/data, caddy/config | Out-Null
Copy-Item examples/Caddyfile.web caddy/Caddyfile
```

编辑 `.env`，填入 `CLOUDFLARE_API_TOKEN`；编辑 `caddy/Caddyfile`，将 `example.com` 换成真实域名。示例每个直接连接客户端 IP 在滑动窗口 1 分钟内最多允许 100 次请求，超限返回 HTTP 429；按实际业务调整。

默认示例返回测试文本。部署应用时，把 `respond` 替换成 `reverse_proxy app:8080` 等后端地址。不要同时保留示例的终止响应和后端代理。

> `app:8080` 只是示例。应用容器必须加入 `caddy-net`，并能通过服务名或网络别名解析为 `app`。Caddy 容器中的 `localhost` 指向 Caddy 自身，不是宿主机或其他容器。连接宿主机时，Docker Desktop 通常支持 `host.docker.internal`；Linux 需按环境配置 host-gateway 或使用可达地址。

### 3. 检查、拉取与启动

以下 Docker 命令同时适用于 PowerShell 和常见 Unix Shell：

```bash
# 检查 Compose；--quiet 避免把解析出的 Token 打印到终端
docker compose config --quiet
docker compose pull

# 校验 Caddy 配置，使用镜像内实际编译的插件
docker compose run --rm --no-deps caddy-web caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile

docker compose up -d
docker compose ps
docker compose logs --tail=100 caddy-web
```

访问 `https://你的域名`。`caddy validate` 检查配置及模块加载，不保证域名解析、Token 权限、实际证书签发或后端连通性均正常。

### 4. 如果网站经过 Cloudflare 代理

将 `examples/Caddyfile.cloudflare` 复制为 `caddy/Caddyfile`，替换域名后按上面步骤验证并部署。

该示例动态获取 Cloudflare 官方网段，只信任来自这些网段的代理请求，并使用 `CF-Connecting-IP` 获取客户端地址。限流键使用 `{http.request.client_ip}`，避免把同一个 Cloudflare 出口下的全部用户算作一个客户端。

**可信代理配置不等于访问白名单**：它不会阻止客户端直接访问源站。需要防止绕过 Cloudflare 时，应在防火墙等入口层限制源站访问。不要无条件信任任意来源的客户端 IP 头；本示例也不适用于未经调整的多层代理链。DNS-01 证书申请与 Cloudflare 是否开启橙云代理是两件不同的事。

## 可选：TCP / 数据库代理

`docker-compose.db.example.yml` 是独立的四层代理示例；默认 Web Compose 不启动它。

1. 复制 `.env.example` 为 `.env`（如果已有 `.env`，不要覆盖其中的 Token）。
2. 把 `L4_UPSTREAM` 改为容器可达的实际后端，例如 `postgres:5432` 或内网 `IP:端口`。模板中的 `192.0.2.10` 是文档专用地址，必须替换。
3. 如果后端是 Docker 容器，将其加入 `caddy-db-net` 并配置对应网络别名；该网络由 DB Compose 创建，无需在后端应用里把数据库端口发布到公网。DB 示例使用独立的 Compose 项目名 `caddy-db`，不会与 Web 部署共用项目或网络。
4. 检查并启动：

```bash
docker compose -f docker-compose.db.example.yml config --quiet
docker compose -f docker-compose.db.example.yml pull
docker compose -f docker-compose.db.example.yml run --rm --no-deps caddy-db caddy validate --config /etc/caddy/caddy.json
docker compose -f docker-compose.db.example.yml up -d
docker compose -f docker-compose.db.example.yml logs --tail=100 caddy-db
```

宿主机应用可通过 `127.0.0.1:15432` 连接，此端口映射默认仅绑定本机。修改监听端口时，需同步修改 JSON 中的 `listen` 和 Compose 端口映射。

此配置只做原始 TCP 转发，没有 TLS 终止、协议匹配或 Caddy 层访问控制。数据库认证与端到端 TLS 应由客户端和后端配置；不要将数据库代理直接暴露公网。镜像也支持 UDP，但此示例不包含 UDP 配置。`caddy-l4` 是仍在开发中的第三方插件，上游可能有破坏性变更。

## 日常运维

```bash
# 校验后热重载（无需重建容器）
docker compose exec caddy-web caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
docker compose exec caddy-web caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile

# 查看模块及其版本
docker compose run --rm --no-deps caddy-web caddy list-modules --versions

# 更新镜像并重建容器
docker compose pull
docker compose up -d

# 停止并移除部署容器；绑定挂载目录仍保留
docker compose down
```

- `/data`（宿主机 `caddy/data`）包含证书、私钥及相关状态；应安全备份，不要随意删除。
- `/config`（宿主机 `caddy/config`）保存 Caddy 的配置状态。
- `.env`、本地 `caddy/` 与 `caddy-db/` 目录已被 Git 忽略。不要提交 Token、私钥或其他生产凭据；`.gitignore` 不能保护已被 Git 跟踪的文件。
- Caddy 配置为只读挂载；编辑宿主机文件后执行 reload。如果编辑器通过替换文件更新单文件挂载，容器可能仍看到旧文件，此时重新创建容器。
- 修改 `.env` 后，reload 不会更新已有容器的环境变量；执行 `docker compose up -d --force-recreate`。
- 不要发布 Caddy 管理 API 端口（默认 2019）到公网。
- Web 网络为 `caddy-net`，DB 示例网络为 `caddy-db-net`；其他应用加入对应网络后，应先移除这些外部连接再执行 `down`，否则网络可能因仍被使用而无法删除。

## 本地构建

```bash
docker build -f Dockerfile.web -t caddy-web:local .
docker build -f Dockerfile.db -t caddy-db:local .
```

需要能访问 Docker Hub 和 Go 模块源。要使用本地镜像，把对应 Compose 文件的 `image` 改为 `caddy-web:local` 或 `caddy-db:local`，不要再执行远端镜像拉取命令。

## CI 与镜像标签

`.github/workflows/build.yml` 在推送至 `main` 或手动触发时，使用矩阵构建 Web / DB 镜像，通过 QEMU 与 Buildx 支持 `linux/amd64`、`linux/arm64`，并使用具有 `packages: write` 权限的 `GITHUB_TOKEN` 推送 GHCR。

发布标签：

```text
ghcr.io/<owner>/<repository>-web:latest
ghcr.io/<owner>/<repository>-web:<完整提交 SHA>
ghcr.io/<owner>/<repository>-db:latest
ghcr.io/<owner>/<repository>-db:<完整提交 SHA>
```

Fork 或迁移仓库后，工作流会按新的 `github.repository` 命名镜像；需同步修改 Compose 中的镜像地址。镜像能否匿名拉取取决于 GHCR 包的可见性，首次发布后应检查包权限。私有包需先使用具有适当读取权限的凭据执行 `docker login ghcr.io`。

当前基础镜像 `caddy:2-*` 和插件版本没有固定，`latest` 标签也会变化。生产部署建议使用已验证的提交 SHA 标签，最好进一步固定镜像摘要；要保证构建可复现，还需固定基础镜像及 `xcaddy --with` 的插件版本。工作流目前只构建和发布，不执行运行时配置或连通性测试。

## 常见问题

| 现象 | 排查方向 |
| --- | --- |
| Docker 无法连接引擎 | 启动 Docker Desktop / Engine，确认 `docker version` 能显示 Server 信息 |
| GHCR 拉取失败 | 检查 Actions 是否成功、镜像名和标签是否正确、包可见性及登录权限 |
| Caddyfile 挂载错误 | 启动前先创建真实的 `caddy/Caddyfile` 文件，不要让 Docker 把缺失路径创建成目录 |
| 证书申请失败 | 检查容器 Token、Zone 权限、域名公共 DNS、DNS 传播与出站网络；查看 Caddy 日志 |
| DNS 验证超时 | 检查 `_acme-challenge` TXT 记录和 DNS 缓存；必要时按 Cloudflare DNS 插件文档配置 `resolvers` |
| 502 / 后端不可达 | 检查地址、容器网络、服务名和端口；不要用 `localhost` 访问其他容器 |
| 所有用户共享一个限流桶 | 如果经过 Cloudflare，改用可信代理示例和客户端 IP 限流键 |
| 不认识 `rate_limit` 或 `layer4` | 检查是否用了正确的定制镜像，用 `caddy list-modules --versions` 核实模块 |

## 参考资料

- [Caddy 官方文档](https://caddyserver.com/docs/)
- [Cloudflare DNS 插件：Token 权限与 DNS-01 配置](https://github.com/caddy-dns/cloudflare)
- [Cloudflare 可信代理 IP 插件](https://github.com/WeidiDeng/caddy-cloudflare-ip)
- [IP 范围组合插件](https://github.com/fvbommel/caddy-combine-ip-ranges)
- [DNS IP 范围插件](https://github.com/fvbommel/caddy-dns-ip-range)
- [请求限流插件](https://github.com/mholt/caddy-ratelimit)
- [Caddy Layer 4 插件与示例](https://github.com/mholt/caddy-l4)
