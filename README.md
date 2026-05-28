# CQResourceHub

CQResourceHub is a curated technical index and external link aggregation platform designed for developers, researchers, and system administrators who need to quickly locate domain-specific assets, community-driven datasets, or niche web services. The project targets users working across distributed systems, digital archives, and experimental web infrastructures by providing a verified, manually maintained list of external resources alongside local tooling to validate their availability. Unlike generic bookmark managers or search engines, CQResourceHub focuses on stability, long-term reference integrity, and minimal dependencies.

## 功能概览

- **Automated Link Health Check** – Periodically verifies each external URL against HTTP status codes and TLS validity, reporting broken links via structured logs.
- **Metadata Extraction** – Fetches and caches title, description, and last-modified headers from each resource to aid offline browsing.
- **Tag-Based Filtering** – Allows users to filter resources by custom tags such as `archive`, `org-domain`, `personal-project`, or `network-tool`.
- **Static Site Generation** – Outputs a fully self-contained HTML catalog from the markdown index, usable behind firewalls or on air-gapped machines.
- **Dockerized Deployment** – Includes a multi-stage Dockerfile for running the validation pipeline and serving the static site with Nginx.
- **Prometheus Exporter** – Exports link validation metrics (total checks, failure count, latency percentiles) for integration with monitoring stacks.
- **Plaintext Fallback** – Provides a `resources.txt` snapshot of all URLs for shell scripts or wget/curl automation.

## 应用场景

1. **Internal documentation portal for research groups** – A lab studying web archiving can use CQResourceHub to track community servers (e.g., emha-shows.org, stpaulsbridgeport.org) and alert when a resource becomes unavailable.
2. **Local mirror planning** – System administrators preparing offline mirrors of small-to-medium scale community sites can use the resource list as a source-of-truth for wget crawling scripts.
3. **Security auditing of third-party domains** – Security analysts can feed the URL list into automated scanners to monitor certificate expiry or content drift across personal domains like huangliang.org and zohao.net.
4. **Static site generator test suite** – Developers building URL parsers or markdown link checkers can use this repository's strict "no rewrite" list as a regression test fixture.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/cqresourcehub/cqresourcehub.git
cd cqresourcehub

# Install dependencies (Python 3.9+ and pip)
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Run the validation pipeline (checks all external URLs)
python validate_links.py --input resources.md --output report.json

# Generate static site
python build_static.py --input resources.md --template templates/index.html --output public/

# Start local preview server
python -m http.server 8000 --directory public/
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Python | 3.9 - 3.11 | 核心运行时，用于链接验证与静态生成 |
| requests | 2.28.0+ | HTTP 探测与头信息提取 |
| beautifulsoup4 | 4.11.0+ | 解析资源页面的 title 和 meta 标签 |
| prometheus-client | 0.16.0+ | 可选，仅当启用监控端点时需要 |
| Docker | 20.10+ | 可选，用于容器化部署与验证 cron job |
| Nginx | 1.20+ | 可选，生产环境静态文件服务 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户指南 | `docs/user-guide.md` | 如何添加个人资源、手动触发验证、解读验证报告 |
| 运维手册 | `docs/operations.md` | 如何设置定时验证任务、更新 Prometheus 指标、备份静态站点 |
| 开发参考 | `docs/development.md` | 验证器类结构、扩展自定义提取器、编写单元测试 |
| 设计决策 | `docs/design-decisions.md` | 为何禁止 URL 规范化、为何保留裸域名与带协议原样输出 |

## 资源列表

社区与技术参考资源

cqbj.org  
emha-shows.org  
stpaulsbridgeport.org  
huangliang.org  
zohao.net  
gbdls.net

## 项目结构

```
cqresourcehub/
├── .github/                     # GitHub Actions 工作流 (自动验证)
│   └── workflows/
│       └── daily-check.yml      # 每日 02:00 执行验证
├── docs/                        # 文档目录
│   ├── user-guide.md            # 用户操作流程
│   ├── operations.md            # 运维指令与备份策略
│   ├── development.md           # 扩展开发指南
│   └── design-decisions.md      # 架构与约束说明
├── src/                         # 源代码
│   ├── validator.py             # 链接验证核心逻辑 (含重试与超时)
│   ├── extractor.py             # 元数据提取 (标题/描述/最后修改)
│   ├── static_gen.py            # 从 markdown 生成静态 html
│   ├── metrics.py               # Prometheus 指标收集
│   └── cli.py                   # 命令行入口
├── templates/                   # Jinja2 静态站点模板
│   ├── index.html               # 资源总览页
│   └── detail.html              # 单个资源详情页模板
├── tests/                       # 单元测试与集成测试
│   ├── test_validator.py        # 模拟 HTTP 响应测试
│   └── test_extractor.py        # 元数据解析测试
├── resources.md                 # 主资源列表 (原始 URL 条目)
├── resources.txt                # 纯文本备份，每行一个 URL
├── requirements.txt             # Python 依赖锁定
├── Dockerfile                   # 多阶段构建 (检查器 + Nginx)
├── docker-compose.yml           # 本地测试编排
├── README.md                    # 当前文件
└── LICENSE                      # MIT 许可证
```

## 贡献指南

1. **Fork 仓库并创建功能分支** – 从 `main` 分支切出新分支，命名如 `feat/add-resource` 或 `fix/url-typo`。
2. **更新资源列表文件** – 编辑 `resources.md` 或 `resources.txt`，新增或修改 URL 时必须严格遵守“原样输出”规则：不得添加协议、不得删除 www、不得改变大小写、不得添加尾部斜杠。
3. **运行本地验证** – 执行 `python validate_links.py --input resources.md` 确保所有新增 URL 至少返回 HTTP 200/403/401 (不接受 404/5xx)。
4. **提交并签署贡献者协议** – 在 PR 描述中注明已阅读并同意 [CONTRIBUTING.md](CONTRIBUTING.md) 中的代码规范与 DCO 要求。
5. **发起拉取请求** – 等待 CI 通过 (包括链接检查、单元测试、构建静态站点)，至少一位 maintainer 审核后合并。

## 常见问题

**Q: 为什么某些资源 (如 cqbj.org, zohao.net) 访问时返回连接超时或证书错误？**  
A: 这些资源可能运行在实验性网络或自签名证书环境。CQResourceHub 仅验证可达性 (TCP 握手 + HTTP 状态码)，不强制要求有效 TLS 证书。超时资源会被标记为 `unreachable` 并进入重试队列 (下次验证周期自动重试)。用户可通过 `validate_links.py --insecure` 跳过证书验证。

**Q: 我可以将本项目用作任意 URL 的通用监控器吗？**  
A: 可以，但注意本项目设计初衷是低频率、人工审核的资源索引，默认验证间隔为 24 小时。如需秒级监控或大规模 URL 集 (>2000 条)，请考虑替代方案如 `Uptime Kuma` 或 `Blackbox Exporter`。本项目不做分布式探测或 SLA 承诺。

**Q: 如何请求添加新的外部链接到资源列表？**  
A: 请按照贡献指南提交 PR 修改 `resources.md`。新链接需满足两条基本规则：不托管非法内容，且在同一网络环境下 (PR 提交者) 至少可被 wget/curl 访问。不接受明显的临时域名或短链接服务。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:15
