# SCORE Registry

SCORE Registry 是一个面向域名资产管理与网络服务发现的开源基础设施项目。该项目旨在为网络运维人员、安全研究员以及域名投资从业者提供一套轻量化、可扩展的域名注册信息聚合与健康度检测工具链。通过标准化采集与可视化呈现，SCORE Registry 帮助用户快速掌握一批域名的基本注册状态、服务存活情况以及基础网络属性，从而降低人工逐一手动查询的成本，提升批量域名管理的效率。本项目主要解决在中小规模域名资产管理过程中缺乏统一、自托管、可编程查询入口的问题，适用于内部运维数据看板、外部威胁情报轻量级采集以及个人域名组合规性自查等场景。

## 功能概览

- **批量域名可达性探测**：支持对预设域名列表进行 ICMP Ping 与 TCP 端口连通性检测，输出结构化结果，便于自动化告警集成。

- **WHOIS 注册信息聚合**：集成公共 WHOIS 查询接口，自动提取域名注册日期、过期日期、注册商及名称服务器信息，并缓存结果以减少重复查询。

- **HTTP/HTTPS 服务指纹识别**：对域名发起 HTTP/HTTPS 请求，收集响应头、状态码、服务器类型及 TLS 证书基础信息，用于服务资产盘点。

- **定时巡检与状态变更通知**：内置轻量级调度器，支持按小时或每日执行巡检任务，当域名状态（如可达性、证书有效期）发生显著变化时触发 Webhook 通知。

- **RESTful API 与 Web 管理面板**：提供只读 API 接口用于第三方系统集成，同时附带一个简洁的 Web 仪表盘，用于可视化展示域名健康状态与历史趋势。

- **数据导入导出**：支持通过 CSV 或 JSON 格式批量导入域名列表，并支持将检测结果导出为结构化文件，便于离线分析或备份。

- **插件化输出适配器**：允许将检测结果推送至 Elasticsearch、InfluxDB 或标准输出，方便与现有监控系统（如 Grafana、Prometheus）对接。

## 应用场景

- **企业内网域名资产梳理**：运维团队可利用 SCORE Registry 定期扫描内部 DNS 记录中未更新的过期域名，避免因域名释放或被抢注导致的安全风险。

- **安全团队外部攻击面监测**：安全分析师可将疑似恶意域名批量导入系统，通过持续检测其服务变化与证书信息，辅助判断基础设施迁移或恶意活动迹象。

- **域名投资组合健康检查**：个人或机构持有大量域名时，可使用本项目批量检查续费到期日、DNS 解析一致性以及访问速度，防止因忘记续费而丢失高价值域名。

- **DevOps 流水线前置检查**：在 CI/CD 流程中集成 API 调用，于部署前验证依赖的外部域名是否可访问，减少因外部服务不可用导致的发布失败。

- **教育科研网络测量**：高校或研究机构可利用本项目对特定 Top-Level Domain 下的域名进行随机采样探测，获取区域性的域名服务存活率统计数据。

## 快速开始

以下步骤适用于 Linux/macOS 环境，确保系统已安装 Git、Go 1.21+ 或 Python 3.10+（根据实现语言选择，本项目提供 Go 二进制版本）。

```bash
# 克隆仓库
git clone https://github.com/score-registry/score-registry.git
cd score-registry

# 使用 Go 编译（推荐）
go mod download
go build -o score-registry ./cmd/server

# 启动服务，默认监听 8080 端口，使用内置 SQLite 数据库
./score-registry --config ./configs/local.yaml

# 或使用 Docker 快速运行（需预先安装 Docker）
docker build -t score-registry:latest .
docker run -p 8080:8080 -v ./data:/app/data score-registry:latest
```

首次启动后，可通过 Web 界面 `http://localhost:8080/dashboard` 访问管理面板，默认管理员账号为 `admin`，密码在启动日志中随机生成，请及时修改。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|----------|----------|------|
| Go 编译器 | 1.21 或更高 | 用于编译核心服务，若使用预编译二进制则无需安装 |
| SQLite | 3.35 或更高 | 内嵌数据库，无需额外部署，用于存储域名配置与检测历史 |
| Docker Engine | 20.10 或更高 | 仅当选择容器化部署时需要 |
| GNU Make | 3.81 或更高 | 可选，用于简化构建命令（如 make build, make test） |
| curl / wget | 任意稳定版 | 用于 API 接口调试或健康检查脚本 |
| jq | 1.6 或更高 | 推荐安装，便于在命令行解析 JSON 格式的 API 返回结果 |
| 网络访问 | 出口 80/443 及任意 UDP 端口 | 执行 HTTP 探测与 WHOIS 查询时需要外部网络连通性 |

## 文档导航

| 层面 | 目录/文件 | 回答的问题 |
|------|-----------|------------|
| 用户手册 | `docs/user-guide/configuration.md` | 如何通过 YAML 配置文件调整日志级别、探测超时、通知渠道等参数？ |
| 用户手册 | `docs/user-guide/api-reference.md` | RESTful API 的端点列表、请求参数格式及返回字段含义是什么？ |
| 运维指南 | `docs/operations/deployment.md` | 如何将服务部署到生产环境，并使用 PostgreSQL 替换默认 SQLite？ |
| 运维指南 | `docs/operations/monitoring.md` | 如何通过 Prometheus Exporter 暴露内部指标，并配置 Grafana 面板？ |
| 开发文档 | `docs/development/architecture.md` | 项目的模块划分、数据流走向以及扩展一个新探测插件需要实现哪些接口？ |
| 开发文档 | `docs/development/testing.md` | 如何运行单元测试、集成测试以及模拟外部 WHOIS 服务进行离线测试？ |

## 资源列表

以下外部资源为本项目的参考数据源与服务发现目标，用于展示系统功能或作为默认示例数据。所有资源均按原始形式收录，用户可根据需要替换为自己的目标域名列表。

**亚洲域名集合（示例数据集 A）**

scorem.asia

scoren.asia

scorenow.asia

scorewin.asia

scorex.asia

scx.asia

## 项目结构

```
score-registry/
├── cmd/                            # 可执行程序入口
│   ├── server/                     # 主服务启动模块，解析命令行参数
│   │   └── main.go                 # 加载配置、初始化数据库与调度器
│   └── agent/                      # 独立采集代理模式，用于分布式部署（可选）
│       └── main.go                 # 仅执行探测任务并上报至中心 API
├── internal/                       # 内部核心逻辑，不对外暴露为库
│   ├── probe/                      # 探测引擎实现，包含 ping、tcp、http 等检查器
│   │   ├── ping.go                 # ICMP 往返时延测量与丢包率计算
│   │   ├── tcp.go                  # TCP 端口连接超时与 Banner 抓取
│   │   └── http.go                 # HTTP/HTTPS 请求封装与 TLS 解析
│   ├── registry/                   # WHOIS 数据聚合与缓存管理
│   │   ├── whois.go                # 调用公共 WHOIS 服务器，解析 Raw 输出
│   │   └── cache.go                # 内存/文件两级缓存策略，降低重复查询
│   ├── scheduler/                  # 定时任务调度，基于 cron 表达式触发
│   │   └── cron.go                 # 封装 robfig/cron 库，支持动态添加/移除任务
│   ├── notifier/                   # 通知适配器，支持 Webhook、邮件、Telegram
│   │   ├── webhook.go              # JSON 格式 POST 到自定义 URL
│   │   └── log.go                  # 仅将变更事件写入日志文件（默认）
│   └── api/                        # RESTful 路由与处理函数
│       ├── routes.go               # 注册 /api/v1/domains, /api/v1/status 等端点
│       └── handlers.go             # 请求参数校验、调用业务层并格式化响应
├── pkg/                            # 可复用的公共库，允许外部引用
│   ├── models/                     # 领域模型定义（Domain, ProbeResult, Alert）
│   │   └── domain.go               # 含 gorm 标签，支持 ORM 映射
│   └── utils/                      # 工具函数：网络地址处理、时间格式化、随机字符串
│       └── net.go                  # CIDR 校验、DNS 解析辅助函数
├── configs/                        # 配置文件模板与示例
│   ├── local.yaml                  # 本地开发环境配置（日志 debug、探测间隔 30s）
│   └── production.yaml             # 生产推荐配置（日志 info、探测间隔 3600s、启用 PostgreSQL）
├── web/                            # Web 管理面板前端资源
│   ├── static/                     # CSS/JS 静态文件，内嵌于 Go 二进制
│   │   ├── style.css               # 基于 Bootstrap 5 定制的暗色主题
│   │   └── app.js                  # Vue.js 实现的域名列表与状态图表交互
│   └── templates/                  # 服务端渲染模板（用于 Dashboard 首页）
│       └── index.html              # 包含概览统计卡片与最近探测记录表格
├── scripts/                        # 辅助脚本，用于初始化数据或迁移
│   ├── seed.go                     # 生成示例域名数据并写入数据库
│   └── migrate_db.go               # 数据库 schema 版本升级工具
├── test/                           # 集成测试与性能压测脚本
│   ├── integration/                # 依赖真实外部 WHOIS 服务的测试用例
│   │   └── whois_test.go           # 模拟网络超时与返回异常场景
│   └── benchmark/                  # 并发探测性能测试，输出每秒请求数
│       └── probe_bench_test.go     # 使用 go test -bench 运行
├── Dockerfile                      # 基于 Alpine 构建的最小化镜像，含 ca-certificates
├── docker-compose.yml              # 可选附加服务：Prometheus + Grafana 组合示例
├── Makefile                        # 封装 build/test/clean 等常用命令
├── go.mod                          # Go 模块依赖声明，含 github.com/robfig/cron/v3 等
├── go.sum                          # 依赖校验和文件
└── README.md                       # 本文档
```

## 贡献指南

我们欢迎所有形式的贡献，包括但不限于新增探测协议、优化 WHOIS 解析逻辑、改进 Web 界面交互、完善单元测试覆盖以及文档修正。为确保协作顺畅，请遵循以下步骤：

1. 查阅 `issues` 列表，认领未被分配的任务，或创建新 issue 描述您发现的问题或期望的新功能。对于较大改动，建议先通过 issue 与维护者讨论技术方案，避免无效投入。

2. 从 `main` 分支创建功能分支，分支命名采用 `feat/功能描述` 或 `fix/问题描述` 格式，例如 `feat/dns-probe`。确保本地开发环境已按照 `docs/development/architecture.md` 中的指引搭建完毕。

3. 提交代码前，执行 `make lint` 和 `make test` 确保代码风格符合 golangci-lint 规范，且所有已有测试用例通过。新增逻辑需附带对应的单元测试，测试文件置于包目录下，命名以 `_test.go` 结尾。

4. 提交信息使用清晰的语言描述变更内容，推荐采用 Conventional Commits 格式（如 `feat: add DNS resolution probe` 或 `fix: handle empty whois response`）。提交后推送至远程仓库，并开启 Pull Request 到 `main` 分支。

5. PR 描述中请关联相关 issue 编号，并简要说明测试覆盖情况以及是否对配置或数据库结构产生破坏性变更。至少一名维护者审阅通过后，CI 流水线（含构建、测试、镜像构建）将自动运行，全部通过后即可合入。

## 常见问题

**Q：系统默认使用 SQLite，如何迁移到 PostgreSQL 以支持更高并发写入？**

A：本项目通过 GORM 支持多种数据库驱动。您只需在 `configs/production.yaml` 中将 `database.driver` 改为 `postgres`，并配置 `database.dsn` 为 PostgreSQL 的连接字符串（如 `host=localhost user=score password=xxx dbname=score port=5432 sslmode=disable`）。首次启动时，系统会自动执行 schema 迁移，现有数据可通过内置的 `scripts/migrate_db.go` 工具从 SQLite 导出并导入 PostgreSQL。建议在迁移前备份原始数据库文件。

**Q：探测任务运行一段时间后，发现部分域名 WHOIS 信息查询频繁超时，应如何优化？**

A：公共 WHOIS 服务器通常有频率限制和访问控制。建议采取以下措施：1）在配置文件中增大 `probe.whois_timeout` 值（默认 10 秒）至 30 秒；2）启用缓存机制（默认开启），将 `registry.cache_ttl` 设置为 24 小时以上，减少重复查询；3）对于稳定的大批量扫描，可考虑使用私有 WHOIS 代理服务，并在 `internal/registry/whois.go` 中替换默认的服务器地址列表。另外，请确保运行主机的出口 IP 未被列入临时黑名单，必要时可配置代理出口。

**Q：Web 面板显示的域名状态与手动 curl 访问结果不一致，如何排查？**

A：该问题通常源于网络环境差异或 DNS 解析缓存。首先检查服务器所在主机的 `/etc/resolv.conf` 配置，确保 DNS 解析器可用。其次，查看 `logs/score-registry.log` 中的详细探测日志，关注 `http_probe` 记录的响应码和耗时。若使用 Docker 部署，请确认容器网络模式为 `host` 或 `bridge` 且正确映射端口。此外，部分域名可能启用 GeoIP 区域限制，导致从服务器所在地区访问与您本地 curl 结果不同。您可以在 `configs/local.yaml` 中调整 `probe.user_agent` 和 `probe.http_headers` 模拟特定客户端行为。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-29 23:26:00
