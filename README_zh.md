<div align="center">

<img src="web/public/logo.svg" width="84" alt="ARTEX 标志" />

# ARTEX

**会留下完整凭据记录的自主渗透测试。**


自托管的多智能体攻防安全平台。规划器负责探索，工作者执行真实工具，
每一条发现都与能够证明它的资产和 HTTP 流量绑定在一起。

[![Release](https://img.shields.io/github/v/release/BaaRai/ARTEX?label=release&color=6b34db)](https://github.com/BaaRai/ARTEX/releases)
[![License](https://img.shields.io/github/license/BaaRai/ARTEX?color=6b34db)](LICENSE)
[![CI](https://github.com/BaaRai/ARTEX/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/BaaRai/ARTEX/actions/workflows/ci.yml)
[![Go](https://img.shields.io/github/go-mod/go-version/BaaRai/ARTEX?color=6b34db)](go.mod)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20server-5865F2?logo=discord&logoColor=white)](https://discord.gg/VKyvMTcgXh)

[快速开始](#快速开始) · [截图](#截图) · [工作原理](#工作原理) · [安装](#安装) · [配置](#配置) · [安全](SECURITY.md) · [English](README.md)

[![Join us on Discord](https://img.shields.io/badge/JOIN%20US%20ON-DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/VKyvMTcgXh)

</div>

---

ARTEX 是一个自托管、由 LLM 驱动的渗透测试平台。它不是套在扫描器外面的聊天外壳：
规划器把目标拆解为意图，工作者用真实工具执行它们，结果被写回
**两张相互关联的图**：一张记录你对目标的已知信息，另一张记录测试的进展。
每一条发现都可以携带能够证明它的请求与响应记录，每一个自主动作都要经过
范围规则、审批门和预算的约束。

- **它在探索，而不是在聊天。** 目标分解、意图派发、工作者执行与写回构成一个闭环，
  持续推进直到目标被证明。
- **两张图，一条审计链。** 共享资产图记录*存在什么*；每任务的探索图记录
  *尝试过什么、产生了什么、以及为什么*。锚点把两者关联起来。
- **带证据的发现。** 录制型 MITM 代理与浏览器扩展捕获真实流量；
  发现、证据引文和复测都绑定到具体的请求/响应。
- **有刹车的自主性。** 人在回路的审批、argv 前缀规则、范围/拒绝门、
  token 与轮次预算、目标噪声调节器，以及对工具输出的提示注入隔离。
- **自托管且模型无关。** 单个 Go 二进制文件内嵌 Next.js 界面，配合 PostgreSQL、
  你自己的 Anthropic/OpenAI 兼容端点，或本地 Ollama。

---

## 快速开始

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env            # set POSTGRES_PASSWORD (and optionally an LLM key)
docker compose up -d --build    # builds from this checkout, starts PostgreSQL
```

打开 **http://localhost:8787**。首次访问时 `/setup` 会要求输入启动时打印的一次性设置令牌：

```bash
docker compose logs artex | grep "Setup token"
```

> 多架构发布镜像（`linux/amd64`、`linux/arm64`）将从下一个带标签的版本开始发布到
> GitHub Container Registry 的 `ghcr.io/baarai/artex`；v0.7.0 早于该发布步骤。
> 关于拉取预构建镜像以及所有其他安装方式（脚本、二进制、源码、发布归档），
> 参见[安装](#安装)。

---

## 多提供者工作者

在 **System → LLM** 中，配置你要使用的配置档。在 **System → Settings** 中，
在启动任务前把并发工作者数量设为至少 **2**（该数量对之后启动的任务生效）。
在 **System → Agents → Worker** 中，让模型保持"跟随任务"；固定的 Worker 模型
会优先于轮换。

创建任务时，在 **LLM config chain** 中同时选中两个配置档，调整它们的顺序，
并启用 **Enable multi-LLM worker rotation**。对于已有任务，打开它的
LLM 配置控件，修改开关或配置档顺序，然后保存。

轮换会把连续的工作者意图按 A、B、A、B 分配，与完成顺序无关。
不同的意图可以在不同提供者上并发执行；每个意图都保持其选择的提供者，
除非发生故障转移。规划器和其他未绑定的角色继续使用任务当前的配置档。
关闭轮换会恢复按顺序的任务级故障转移。被排除的提供者会被跳过，
因此固定在已耗尽配置档上的意图会回退到任务当前的配置档，而不是重试它；
轮换会继续循环整个列表，而不会围绕失效的提供者做再平衡。
保存配置链会重置它们的失败状态。更改不会中断进行中的调用。
轮换游标在服务器重启后重新开始，保存配置链不会重置它；
配置档顺序和开关保持持久化。

任务创建 API 和 `PUT /api/tasks/{id}/llm` 接受在有序的 `llm_profile_ids`
之外传入 `llm_rotate: true`。在更新时省略 `llm_rotate` 会保留其原值。

## 截图

| 任务 | 发现 |
| :---: | :---: |
| ![任务](screenshots/tasks.png) | ![发现](screenshots/findings.png) |

| 任务执行：会话与工具调用 | 探索图 |
| :---: | :---: |
| ![执行](screenshots/sessions.png) | ![探索图](screenshots/graph.png) |

| 资产覆盖图 | 流量录制 |
| :---: | :---: |
| ![资产覆盖图](screenshots/assets_test.png) | ![流量](screenshots/traffic.png) |

| 人在回路的聊天 | 拦截审批 |
| :---: | :---: |
| ![聊天](screenshots/chat.png) | ![拦截](screenshots/intercept.png) |

<details>
<summary>更多截图（资产、智能体、LLM、日志）</summary>

| 资产 | 智能体管理 |
| :---: | :---: |
| ![资产](screenshots/assets.png) | ![智能体](screenshots/agents.png) |

| LLM 配置 | 后端日志 |
| :---: | :---: |
| ![LLM](screenshots/llm.png) | ![日志](screenshots/logs.png) |

</details>

---

## 工作原理

### 双图架构：探索图 + 资产图

ARTEX 把*目标是什么*与*测试进行到什么程度*分离为两张独立的图，
并通过锚点关联：

- **资产图（跨任务共享）。** `root_domain / subdomain / ip /
  service / app / endpoint` 的唯一事实来源，由公司拥有。
  父子关系和去重键由程序计算；智能体只提交原始观察。
- **探索图（每任务一张）。** 任务的推理与进展：`goal / intent / fact /
  finding / hint` 节点，由 `spawns / derived_from / yields / proves`
  边连接成一条血缘链。
- **锚点把两者关联起来。** `exploration_anchors(node_id, asset_id)` 把意图、事实和发现
  绑定到具体资产：某个方向触及了哪些资产，以及哪些意图测试了给定资产。
  这也支撑了**资产测试覆盖**和覆盖图。

```mermaid
flowchart LR
  subgraph EG["Exploration graph (per-task · advance chain)"]
    direction TB
    G["goal"]
    I1["intent A"]
    F1["fact"]
    I2["intent B"]
    FD["finding (vulnerability)"]
    G -->|spawns| I1
    I1 -->|yields| F1
    F1 -->|derived_from| I2
    I2 -->|proves| FD
  end
  subgraph AG["Asset graph (globally shared · source of truth)"]
    direction TB
    RD["root_domain"]
    SD["subdomain"]
    SV["service"]
    EP["endpoint"]
    RD --> SD --> SV --> EP
  end
  I1 -. anchor .-> SD
  F1 -. anchor .-> SV
  I2 -. anchor .-> EP
  FD -. anchor .-> EP
```

**规划器**读取探索图、判断目标，只在存在未覆盖的方向时才派发意图；
**工作者**认领一个意图，执行它，把资产/事实/发现写回两张图，然后停止。

### 引擎循环

引擎是事件驱动的：任何图变化都会唤醒规划器，工作者认领并执行意图，
写回触发下一轮，直到 `prove_goal` 关闭任务。

```mermaid
sequenceDiagram
  autonumber
  participant EV as graph-change debounce
  participant P as planner
  participant FR as frontier intent queue
  participant W as worker
  participant PX as recording proxy
  participant DB as dual graphs + activity

  EV-->>P: wake up
  P->>DB: read situation (graph_overview prefetch + coverage/scope)
  P->>FR: dispatch 0..N intents (with asset_ids)
  Note over P,FR: most wake-ups dispatch 0 (no new direction means done)
  W->>FR: claimNext claims one intent
  W->>DB: fetch the raw assets of the intent's asset_ids
  W->>PX: real tool execution (Kali / Bash / HTTP)
  PX-->>W: response (fully traced + CA verified)
  W->>DB: write back fact / asset / finding + per-step activity
  DB-->>EV: graph change
  EV-->>P: wake again (closed loop)
```

### 持久的攻击链，共享的工作者记忆

真实的攻击链是多步骤且有序的（发现注入 → 获取凭据 → 横向移动）。
规划器维护一份**跨唤醒按任务保留的待办清单**：它记录一次攻击链，
然后只在前提条件被事实满足时才派发下一步。

工作者之间还可以**互相搜索执行轨迹**（`search_all_worker_traces`、
`list_worker_traces`、`get_worker_trace`）。从未成为正式事实的观察
（一条错误消息、一段响应片段、一个隐藏参数）仍然可以被下一个工作者复用，
同时每个工作者仍被限制在其认领的意图之内。

---

## 功能特性

### 证据，而不是聊天记录

- **录制型 MITM 代理**（`:8788`），使用生成的 CA：每一次 Bash/HTTP 工具调用都被追踪，
  请求/响应证据可以绑定到发现。
- **浏览器扩展**（`extension/`），用于需要认证的目标：登录一次（含验证码、邮件 OTP、
  2FA），捕获会话，请求/响应会进入同一个流量存储。

  <details>
  <summary>使用流量捕获扩展</summary>

  - 从 `extension/` 加载未打包的扩展（Chrome/Edge：开发者模式 → 加载已解压的扩展程序）；
  - 在弹出窗口中设置你的 ARTEX URL 和令牌，然后在你正在浏览的标签页上点击
    **Start capture**；
  - 正常使用该站点；文本请求/响应会批量提交到 `POST /api/traffic/ingest`
    （需要认证）。二进制主体（图片、字体）会被跳过，主体在 256 KiB 处截断，
    每批最多 50 条；
  - 完成后点击 **Stop**。所有内容都保留在你本地的流量存储中。

  </details>
- **经过验证的发现**：发现带有 POE 级别、验证状态和备注；只有当绑定的证明/响应
  与逐字的证据引文都支持时，发现才会是 `verified`。Gzip/deflate 主体在引文检查前
  会被解码。发现表格支持批量更新状态，报告和导出会把每条发现的证明强度
  显示在状态旁边。
- **流量重放**：打开一条捕获的交换，从流量详情重放记录的请求（方法、URL、
  头部和存储的主体）；当只加载了主体预览时，重放保持禁用。
- **漏洞复测循环**：专门的 `retester` 智能体用可选的已修复版本/条件重新运行发现，
  记录 `Still reproducible / Fixed / Cannot confirm`，并可以把发现自动移到
  `Fixed`。原始证据和报告都会保留。
- **报告与导出**：发现、证据和任务归档，流量快照在静态存储中保持加密。

### 不拖慢速度的控制

- **拦截门**：每一次工具调用都可以要求人工审批，规则支持 `string`、
  `regex` 或 **argv 前缀**。argv 规则是由 1 到 8 个词元组成的 JSON 数组（仅限 Bash，
  例如 `["git","push"]`）；它只匹配解析后前缀与模式完全相等的单条简单命令。
  管道、列表、重定向、前缀赋值、子 shell、后台任务、包装程序以及命令/参数替换
  都不会匹配；标志位按构造被忽略（`["git","push"]` 能覆盖 `git push --force`，
  但 `git -C /repo push` 什么也匹配不上）。每次审批都会记录决策者：
  `human`、`rule`、`model` 或 `system`。
- **范围与目标门**：范围行定义覆盖分母；不在声明范围内的资产不会被探索。
  目标门（默认关闭，仅限 API）可以拒绝未获批准的目标地址。
- **预算**：`ARTEX_TASK_BUDGET_TOKENS` / `ARTEX_TASK_BUDGET_TURNS` 限制整个任务
  （规划器和工作者）的消耗；`ARTEX_INTENT_BUDGET_TOKENS` / `ARTEX_INTENT_BUDGET_TURNS`
  限制单次工作者运行。接近上限时任务进入强制收尾；当剩余预算无法覆盖时，
  工作者不会启动。已经计入 `llm_usage` 的消耗在重启后会被恢复。
  已经处于收尾保留额度内的任务只剩该保留额度，因此恢复后的运行会直接收尾，
  而不会再启动另一个工作者。单个工作者的成本估计从默认值（50,000 token
  和 10 轮）重新开始，直到本进程中有一个工作者完成。
- **噪声调节器**：`ARTEX_NOISE_PROFILE=quiet|balanced|aggressive` 调节 ARTEX
  发往目标的请求节奏（按主机的速率、突发、在途上限、抖动、429/503 时的退避、
  短期 GET 缓存）。设置了配置档后，智能体还会收到针对已安装扫描器的
  low-and-slow 标志。
- **不可信输出边界（默认开启）**：工具结果被带有随机数标签的标记包围，
  使模型将其视为数据而非指令。可用
  `ARTEX_UNTRUSTED_BOUNDARY=0` 关闭。

### 资产与覆盖

- **覆盖台账与力导向覆盖图**：范围内资产被高亮为已测试或未测试，
  每个节点都关联了意图、事实和发现。
- **按公司划分的资产图**：跨任务共享，由程序去重，包含
  域名 → 子域名 → 服务 → 端点的包含关系。
- **ScopeSentry 同步**：按项目或任务从
  [ScopeSentry](https://github.com/Autumn-27/ScopeSentry) 实例拉取资产数据，
  按公司范围合并进资产图，供智能体探索。

  <details>
  <summary>从 ScopeSentry 同步</summary>

  - 在 **Asset Sync** 页面，输入 ScopeSentry 地址和 API 密钥；
  - 按**项目**或**任务**选择目标和资产类型（域名 / 子域名 / IP /
    端口 / 站点 / 端点……）；
  - 导入：各行按公司资产范围合并，成为资产图的一部分。

  </details>
- **任务分类、模板、关系与归档**，支持可重复的项目。

### 平台

- **带故障转移的 LLM 配置档**：Anthropic、OpenAI、OpenAI 兼容中继以及免密钥的 Ollama；
  每个任务可配置多个配置档并自动故障转移。
- **Token 计量**：按任务和按会话的用量、缓存读写，以及每次调用的 LLM 记录视图。
- **MCP 服务器、技能、记忆与工作区**：用远程工具和可复用的提示词/剧本素材
  扩展智能体。
- **网络搜索**：智能体的搜索工具使用 Brave、Tavily 或需选择加入的 Keenable 后端，
  在 **System → Settings** 中配置，密钥在静态存储中加密；搜索也可以通过
  自己的代理出站。
- **单一二进制**：Next.js 界面通过 `go:embed` 内嵌；PostgreSQL 是唯一的
  外部依赖。

---

## 安装

> 需要 **PostgreSQL**；探索需要一个 **LLM**（`ANTHROPIC_API_KEY` 或
> `OPENAI_API_KEY`，也可在界面中配置）。

### 方式 1：一键安装脚本（推荐）

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh
```

脚本会检测或安装 Docker，然后提供 **① 全 Docker**（写入 `.env`，运行
`docker compose up -d --build`）或 **② 本地构建并运行**（生成 `config.json`，
构建内嵌二进制并启动）。

打开 **http://localhost:8787**；`/setup` 会要求输入启动时打印的一次性设置令牌
（`docker compose logs artex | grep "Setup token"`）。

界面默认监听 `127.0.0.1`。若要从其他机器访问（或当 ARTEX 运行在 WSL 内、
需要从 Windows 访问时），在 `.env` 中设置 `ARTEX_BIND_ADDR=0.0.0.0`
（设置令牌仍然保护首次运行的认领），或保持回环地址并使用反向代理或 SSH 隧道。

### 方式 2：Docker（Compose 检出构建或预构建 GHCR 镜像）

用 Docker Compose 从检出构建：

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env            # set POSTGRES_PASSWORD, optionally ANTHROPIC_API_KEY
docker compose up -d --build
# → http://localhost:8787
```

检出构建需要 Docker **buildx** 插件（BuildKit）。Docker Desktop 和
get.docker.com 会自带它；发行版软件包和 Homebrew 的 docker CLI（Colima）可能没有。
如果 `docker buildx version` 失败，请安装 `docker-buildx-plugin` 或 `docker-buildx`，
或者在 macOS 上执行 `brew install docker-buildx`。没有它，构建会在第一阶段因
`failed to parse platform` 而停止。

发布工作流会在每个 `v*` 标签时向 GitHub Container Registry 发布多架构镜像
（`linux/amd64`、`linux/arm64`），标签包括 `:latest`、`:v<version>` 和 `:<version>`。
v0.7.0 早于该步骤，因此目前还没有 `artex` 包：在下一个带标签的版本之前，
请使用上面的检出构建，下面的 `docker-compose.ghcr.yml` 和 `docker pull` 会以
`denied` 失败。GHCR 包默认为私有；首次发布后必须把包可见性设置为 Public，
发布工作流会校验镜像可以匿名拉取，否则会使任务失败。

镜像发布后，独立容器需要一个从容器内可访问的既有 PostgreSQL 数据库。
请设置下面的 `ARTEX_PG_*` 变量。示例使用 Docker Desktop 的
`host.docker.internal` 来访问宿主机上的 PostgreSQL。在原生 Linux Docker Engine 上，
若要访问宿主机数据库，请给 `docker run` 加上
`--add-host=host.docker.internal:host-gateway`，或使用你的数据库服务器
可解析的主机名。

```bash
docker pull ghcr.io/baarai/artex:latest

mkdir -p data keys
docker run -d --name artex \
  --security-opt no-new-privileges:true \
  -p 127.0.0.1:8787:8787 \
  -p 127.0.0.1:8788:8788 \
  -e ARTEX_PG_HOST=host.docker.internal \
  -e ARTEX_PG_PORT=5432 \
  -e ARTEX_PG_USER=artex \
  -e ARTEX_PG_PASSWORD='yourpass' \
  -e ARTEX_PG_DBNAME=artex \
  -e ARTEX_PG_SSLMODE=disable \
  -e ARTEX_JWT_KEY_DIR=/app/keys \
  -v "$PWD/data:/app/data" \
  -v "$PWD/keys:/app/keys" \
  ghcr.io/baarai/artex:latest
# → http://localhost:8787  (docker logs artex | grep "Setup token")
```

在 `docker-compose.yml` 和 `docker-compose.ghcr.yml` 中，`POSTGRES_PASSWORD`
作为 ARTEX 自己的变量传入。服务器会把它百分号编码进连接 URL，因此密码可以包含
`/`、`?`、`%`、`@`、`:` 或空格。在 `.env` 中，包含 `#` 的值要用引号括起来，
字面 `$` 要写成 `$$`。`ARTEX_PG_*` 变量直接使用原始密码；在 shell 中请加引号。

镜像内置了扫描器工具链（`nmap`、`nuclei`、`httpx`、`katana`、`ffuf`、`dalfox`、
`sqlmap`、`ripgrep`、`curl`、`npm`……）和内置的 `/app/skills`。下面的 GHCR
Compose 文件持久化 `./keys` 和 `./data`；它不挂载宿主机的 `skills/` 目录，
因此使用镜像内置的技能。

#### 使用预构建镜像的 Compose 栈

`docker-compose.ghcr.yml` 从发布镜像运行同样的 ARTEX + PostgreSQL 栈，
无需检出构建。该镜像尚未发布：v0.7.0 早于 GHCR 发布步骤，在下一个带标签的
版本之前请使用上面的检出构建。第一张镜像发布后，只需下载该文件和 `.env.example` 一次：

```bash
curl -fsSLO https://raw.githubusercontent.com/BaaRai/ARTEX/main/docker-compose.ghcr.yml
curl -fsSLO https://raw.githubusercontent.com/BaaRai/ARTEX/main/.env.example
cp .env.example .env            # set POSTGRES_PASSWORD, optionally an LLM key
docker compose -f docker-compose.ghcr.yml pull
docker compose -f docker-compose.ghcr.yml up -d
# → http://localhost:8787  (docker compose -f docker-compose.ghcr.yml logs artex | grep "Setup token")
```

无需 git 检出即可更新栈：

```bash
docker compose -f docker-compose.ghcr.yml pull
docker compose -f docker-compose.ghcr.yml up -d
```

在 `.env` 中用 `ARTEX_IMAGE_TAG=v0.7.1`（或 `0.7.1`）固定版本；未设置时使用 `latest`。
要使用自定义技能，把它们复制到宿主机目录，并给 `artex` 的 volumes 加上
`- ./skills:/app/skills`，这会覆盖内置的 `/app/skills`。

对于远程 MCP，可以在系统设置中选择 `http`（Streamable HTTP）或 `sse`（传统 SSE）。
传统 SSE 服务器通常用 `GET /sse` 建立事件流，并通过
`/message?sessionId=...` 接收 JSON-RPC；请把 URL 配置为 `/sse`，
并发送 `Authorization: Bearer <token>`。

### 方式 3：预构建二进制（Releases）

从 [Releases](https://github.com/BaaRai/ARTEX/releases) 下载适合你平台的 zip。
其中包含 `artex`、`start.sh`（Windows 上是 `start.bat`）、`skills/` 和 `config.example.json`：

```bash
cp config.example.json config.json   # fill in the database connection
./start.sh                           # → http://localhost:8787
```

请用 `start.sh` / `start.bat` 启动，而不是 `./artex`：它是一个守护脚本，
会在退避后重启进程。要让它保持在后台运行：`nohup ./start.sh >artex.log 2>&1 &`。

#### 校验发布

每个发布都会在 zip 旁边附带 `SHA256SUMS` 和 CycloneDX SBOM
`artex-<tag>.cdx.json`（linux/amd64 二进制中的 Go 模块、前端 `package-lock.json`、
`go.mod`/`go.sum`）。这些 zip 还带有 GitHub 构建来源证明。
在此之前发布的版本两者都没有。

```bash
sha256sum -c SHA256SUMS                           # add --ignore-missing if you downloaded only some zips
gh attestation verify <zip> --repo BaaRai/ARTEX   # built by this repository's release workflow
```

### 方式 4：从源码构建单一二进制

```bash
cd web && npm ci && npm run build:static && cd ..
cp -r web/out server/webui/dist
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex
./start.sh
```

只有 `-tags embedui` 才会把前端内嵌进二进制。

### 方式 5：跨平台发布归档

`build.sh` 构建并内嵌前端、剥离调试信息，默认为 Linux amd64/arm64、
macOS amd64/arm64 和 Windows amd64 写出 zip：

```bash
./build.sh --release
# output: dist/artex-<version>-*.zip

ARTEX_TARGETS=linux/amd64,windows/amd64 ./build.sh --release
./build.sh --target linux/amd64 --upx
```

UPX 默认禁用：自解压二进制可能与某些内核、虚拟化环境或安全策略不兼容。
只有在确认目标运行时支持之后才传 `--upx`。

---

## 配置

**数据库**（`config.json`、`ARTEX_PG_DSN` 或 `ARTEX_PG_*` 环境变量——参见[外部 PostgreSQL](#外部-postgresql)）：

```json
{
  "database": {
    "host": "127.0.0.1", "port": 5432,
    "user": "artex", "password": "yourpass",
    "dbname": "artex", "sslmode": "disable"
  }
}
```

**LLM**：`export ANTHROPIC_API_KEY=sk-...`（或 `OPENAI_API_KEY`），或在界面的
"LLM Configuration" 页面配置；该页面也可以添加本地 Ollama 服务器作为免密钥提供者
（格式 "Ollama"，默认 base URL `http://127.0.0.1:11434/v1`）。可选项：
`ARTEX_LLM_PROVIDER`（`anthropic | openai | openai-responses | ollama | bedrock-gateway`）、
`ARTEX_LLM_MODEL`、`ARTEX_LLM_BASE_URL`、`ARTEX_LLM_PROXY`。

**Base URL 注意事项**：对于 Anthropic 格式，主机**不要**带 `/v1`
（例如 `https://api.anthropic.com`）；ARTEX 会追加 `/v1/messages`。
OpenAI 格式的提供者会追加 `/chat/completions`（`openai-responses` 则追加 `/responses`），
所以它们的 base **确实**以 `/v1` 结尾（例如 `https://api.openai.com/v1`）。

**OpenAI 兼容网关**：任何提供 OpenAI 风格 `/v1/chat/completions` 端点的提供者
都可以通过 **OpenAI** 格式使用——无需专用格式。创建一个格式为 **OpenAI** 的配置档，
把 **Base URL** 设为网关的 `/v1` 根路径，粘贴密钥，然后点击 *Model* 旁边的
**↻** 按钮加载提供者的模型目录（`GET /v1/models`）并选择模型；提供者之后新增的模型
会在下次刷新时出现。例如 [NotHoly](https://notholy.com)（攻防安全模型）使用
base URL `https://api.notholy.com/v1`，API 密钥来自其控制台。

**Bedrock 网关**：在 System → LLM 中选择 **Bedrock gateway**，用于暴露 Bedrock
`InvokeModel` 和 `InvokeModelWithResponseStream` 路径并接受 bearer 令牌认证的网关。
输入网关的 base URL（例如 `https://gateway.example.com/bedrock`）、完整的 Bedrock
模型 ID，以及 **Bearer token** 中的令牌。如有需要，在 **Custom gateway headers** 中
每行输入一个 `Name: Value` 形式的静态头部。ARTEX 会追加
`/model/{model}/invoke`（或 `/invoke-with-response-stream`），发送
`anthropic_version: bedrock-2023-05-31`，并解码 Bedrock 的二进制事件流。
模型 ID 需手动输入；该网关格式没有模型列表操作。令牌和自定义头部值在数据库中
加密，且在界面中只写。编辑网关 URL 需要重新输入令牌，因此已保存的凭据无法通过
修改 URL 被发送到其他主机。该格式面向 bearer 认证的网关；不支持使用 SigV4 凭据
直连 AWS Bedrock。

基于环境变量的设置方式：设置 `ARTEX_LLM_PROVIDER=bedrock-gateway`、
`ARTEX_LLM_BASE_URL`、`ARTEX_LLM_MODEL` 和 `ARTEX_LLM_API_KEY`。可选的
`ARTEX_LLM_CUSTOM_HEADERS` 使用同样的按换行分隔的 `Name: Value` 格式。

**任务归档存储**：默认使用本地磁盘。设置 `ARTEX_ARCHIVE_STORAGE=s3` 可把冷任务包
存储到 S3 兼容的桶中，并在校验后释放其本地包空间。已有的本地归档仍然可用。
关于配置、权限、完整性检查、临时磁盘需求和恢复，参见
[任务归档存储](docs/task-archive-storage.md)。

**并发**：每个任务的工作智能体数量，在 "System Settings" 中设置（默认 3）。

**不可信输出边界（默认开启）**：工作者、规划器、聊天和主智能体的工具结果
都被带有随机数标签的标记包围，使模型将其视为数据而非指令。
未设置或为空时边界开启；设置 `ARTEX_UNTRUSTED_BOUNDARY=0`（或 `false` / `off` / `no`）
可关闭。开销：每个工具结果约 154 字节，外加一条系统备注。

**噪声配置档（默认关闭）**：`ARTEX_NOISE_PROFILE` 调节 ARTEX 发往目标的请求
（WebFetch、HTTP 自定义工具、enrich 探测）。未设置或 `off` 保持当前行为：
不限速、不缓存。`quiet` = 每主机 2 req/s（突发 4、在途 1），`balanced` = 5 req/s
（突发 10、在途 2），`aggressive` = 20 req/s（突发 40、在途 4）。
配置档会加入抖动、在 429/503 时退避（遵守 `Retry-After`、有界重试、仅限
GET/HEAD/OPTIONS）、对相同的在途 GET 去重并短暂缓存（60/30/10 秒；
绝不缓存 POST/PUT/PATCH/DELETE），并每分钟记录一行按主机的噪声日志。
`ARTEX_TARGET_USER_AGENT` 会为未携带 User-Agent 的目标请求设置 User-Agent。
开启流量捕获时，使用代理的 Bash 命令（curl、wget、python-requests）也会被限速，
按主机应用同样的速率和抖动，并计入同样的按主机统计行。在途上限、重试和缓存
仅适用于 ARTEX 自身的请求。这是尽力而为，不是安全边界。nmap 之类的原生扫描器
不会被限速，绕过代理的命令（`--noproxy`、被移除的代理变量）也不会。
关闭捕获时，从 Bash 启动的任何内容都不会被限速。无论哪种情况，
low-and-slow 提示块都会提供速率标志。
System 设置中的 **Target noise** 卡片可在运行时（无需重启）设置该配置档，
并显示按主机的计数器；一旦保存，该设置优先于 `ARTEX_NOISE_PROFILE`。

**扫描器 User-Agent（按任务选择加入）**会为受支持的目标请求添加稳定的 ARTEX
User-Agent，使防守方能够将其与已批准的评估关联起来。参见
[配置与 WAF 分流指南](docs/scanner-user-agent.md)。

**Low-and-slow 智能体指引（默认关闭）**：设置了噪声配置档后，规划器、工作者、
主智能体和聊天智能体会收到一个代码持有的提示块，其中包含该配置档的按主机限制
以及针对已安装扫描器的确切速率/延迟标志。它要求它们每次只测试一个主机、
在 429/503 时退避，并且绝不为赶进度而提高速率。

**运行预算（默认关闭）**：`ARTEX_TASK_BUDGET_TOKENS` / `ARTEX_TASK_BUDGET_TURNS`
限制任务的总消耗（规划器轮次和工作者）；`ARTEX_INTENT_BUDGET_TOKENS` /
`ARTEX_INTENT_BUDGET_TURNS` 限制单次工作者运行。未设置或 `0` 表示不限。
当剩余任务预算无法覆盖工作者的预估成本（已完成工作者的平均值，否则为
50,000 token 和 10 轮）时，工作者不会启动。接近收尾保留额度（5% 与 20,000 token
中的较大者，以及 2 轮）时，任务进入强制收尾：规划器写出摘要和最终目标判断，
工作者只能写回。随后若目标达成，任务以 `done` 结束，否则以 `timeout` 结束。
实际下限：低于 50,000 token 不会有工作者启动；50,000-70,000 通常只够一个工作者
然后收尾；要进行真正的探索，请选择远高于 70,000 的值。创建账本时，
`llm_usage` 中的 planner、worker、judge 和 compactor 行会被重新计入上限，
包括重启之后以及恢复的运行丢弃其账本之后。恢复时已处于收尾保留额度内的任务
不会再得到一个工作者：只剩该保留额度，运行直接收尾。
聊天、目标分解和旁支问题存储在同一任务上，且不计入预算。
单个工作者的平均值不会被恢复（用量行没有运行边界），因此估计从默认值开始，
直到本进程中有一个工作者完成。

**常用标志**：`./start.sh -addr :8787 -proxy :8788`（`-addr` 前端/API，
`-proxy` 流量录制代理）。

### 外部 PostgreSQL

ARTEX 已支持外部 PostgreSQL 16+ 实例——`docker-compose.yml` 中的 `postgres`
服务只是内置的默认项。由于数据库是启动配置、是系统的唯一事实来源，界面中没有
运行时数据库切换器：修改环境变量并重启服务器即可指向另一个实例。

可以用完整连接字符串或各独立部分配置连接：

- **`ARTEX_PG_DSN`**：完整的 PostgreSQL 连接 URL（例如
  `postgres://artex:pass@db.example.internal:5432/artex?sslmode=require`）。设置后它优先于
  `ARTEX_PG_*` 变量，用户名或密码中任何 URL 特殊字符的百分号编码由你负责。
- **`ARTEX_PG_*` 各部分**（当密码包含 `/`、`?`、`%`、`@`、`:` 或空格时推荐——
  ARTEX 会对用户名和密码做百分号编码，并在启动时从环境中移除
  `ARTEX_PG_PASSWORD`）：
  - `ARTEX_PG_HOST` — PostgreSQL 主机
  - `ARTEX_PG_PORT` — PostgreSQL 端口（默认 `5432`）
  - `ARTEX_PG_USER` — 数据库用户
  - `ARTEX_PG_PASSWORD` — 数据库密码（原始值，非 URL 编码）
  - `ARTEX_PG_DBNAME` — 数据库名
  - `ARTEX_PG_SSLMODE` — TLS 模式（`disable`、`require`、`verify-ca`、`verify-full`）

#### 不使用内置 `postgres` 服务的 Compose

要让 ARTEX 通过 Docker Compose 使用外部 PostgreSQL 服务器，请从
`docker-compose.yml` 中移除 `postgres` 服务、`depends_on` 块和 `pgdata` 卷，
并把 `artex` 指向你的数据库：

```yaml
services:
  artex:
    image: ghcr.io/baarai/artex:latest
    security_opt:
      - "no-new-privileges:true"
    environment:
      # Option A: individual parts (recommended; percent-encodes special characters)
      ARTEX_PG_HOST: ${ARTEX_PG_HOST:?Set ARTEX_PG_HOST in .env}
      ARTEX_PG_PORT: ${ARTEX_PG_PORT:-5432}
      ARTEX_PG_USER: ${ARTEX_PG_USER:-artex}
      ARTEX_PG_PASSWORD: ${ARTEX_PG_PASSWORD:?Set ARTEX_PG_PASSWORD in .env}
      ARTEX_PG_DBNAME: ${ARTEX_PG_DBNAME:-artex}
      ARTEX_PG_SSLMODE: ${ARTEX_PG_SSLMODE:-require}
      # Option B: full DSN (overrides ARTEX_PG_* when set)
      # ARTEX_PG_DSN: ${ARTEX_PG_DSN}
      ARTEX_JWT_KEY_DIR: /app/keys
    ports:
      - "${ARTEX_BIND_ADDR:-127.0.0.1}:8787:8787"
      - "127.0.0.1:8788:8788"
    volumes:
      - ./data:/app/data
      - ./keys:/app/keys
    restart: unless-stopped
```

#### 本地磁盘占用（`data/`）

把 PostgreSQL 移到外部主机**并不会**把运行时的 `data/` 目录移出本地磁盘。
`data/` 仍然存储溢出的 HTTP/TCP 流量 blob（`data/traffic/_blobs`）、LLM
记录、任务工作文件和本地任务归档，因此如果 `data/` 位于较小的卷上，繁重的
工作负载仍可能填满宿主机磁盘。请把 `data/` 挂载到容量合适的卷上，并考虑设置
`ARTEX_ARCHIVE_STORAGE=s3`（参见[任务归档存储](docs/task-archive-storage.md)）
把冷任务归档卸载到对象存储。

### 反向代理部署（HTTPS / 仅暴露 443）

前端、API 和 SSE 流共享 8787 端口（二进制默认监听 `127.0.0.1:8787`；
Docker 容器发布在 `127.0.0.1` 上），活动流默认同源，因此
**不需要 `NEXT_PUBLIC_SSE_BASE`**：暴露 443，把 8787 保持在内部。

SSE 保持一条持续推送的长连接，因此代理**必须禁用缓冲**；
否则浏览器能连上，却永远收不到事件。

先重定向明文 HTTP，这样书签里的 `http://` URL 永远不会以未加密方式到达应用：

```nginx
server {
    listen 80;
    server_name your.domain.com;
    return 301 https://$host$request_uri;
}
```

然后是 TLS server：

```nginx
server {
    listen 443 ssl;
    server_name your.domain.com;
    # ssl_certificate / ssl_certificate_key ...

    location / {
        # 512 MiB combined file limit plus 1 MiB of multipart metadata.
        client_max_body_size 513m;
        proxy_request_buffering off;

        proxy_pass http://127.0.0.1:8787;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # SSE essentials: buffering off, long timeouts, HTTP/1.1
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

**代理后面的登录速率限制**：登录允许每个客户端 IP 每分钟 10 次尝试。
在代理后面，每个请求都来自代理的地址，因此若无进一步设置，所有用户共享同一份额度，
攻击者失败 10 次登录就能把所有人（包括管理员）封锁最长 15 分钟。
请保留 `X-Forwarded-For` 那一行，并把 `ARTEX_TRUSTED_PROXIES`（逗号分隔的 CIDR，
默认为空）设置为 ARTEX 看到代理发起连接的地址：

- **nginx 和 ARTEX 都在宿主机上**（二进制、`./start.sh`）：对端是 `127.0.0.1`；
  用 `ARTEX_TRUSTED_PROXIES=127.0.0.1/32` 启动 ARTEX。
- **nginx 在宿主机、ARTEX 在 Docker 中**（`docker-compose.yml`）：连接从 Docker
  网桥网关（一个 `172.x` 地址）进入容器，而不是从 `127.0.0.1`。用
  `docker network inspect artex_default --format '{{(index .IPAM.Config 0).Gateway}}'`
  查找它（网络名是 `<项目目录>_default`），把 `ARTEX_TRUSTED_PROXIES=<gateway>/32`
  放进 `.env`，然后 `docker compose up -d`。

对端在该列表中时，ARTEX 从右往左读取 `X-Forwarded-For`，取第一个不是受信任代理的
地址；来自任何其他对端时该头部被忽略。只信任你自己运行的代理：
受信任的对端可以声称任意客户端地址。

**安全响应头**：每个响应都携带 `X-Content-Type-Options: nosniff`、同源 referrer
策略和 `frame-ancestors 'self'` CSP；控制台文档还会得到 `Permissions-Policy`
以及 COOP/CORP。`Strict-Transport-Security` 只在已知请求为 HTTPS 时发送：
直接通过 TLS，或经由受信任代理的 `X-Forwarded-Proto: https`。
上面同一份列表会启用它，因此在 nginx 前置时，设置 `ARTEX_TRUSTED_PROXIES` 后
443 server 就会以 HSTS 应答。

> 只有当 SSE 需要与页面不同的源（例如专用子域名）时，才应在**构建时**设置
> `NEXT_PUBLIC_SSE_BASE`（它在 `next build` 期间被烤进静态包；
> 在容器运行时设置它没有效果）。

---

## 运维

### 排查空的工具调用

在任务的会话记录中，展开受影响的工具调用，对比 **Command** 和 **Output**。
`UNTRUSTED_OUTPUT` 标记标识了工具输出周围的边界。它们是预期行为，
排查期间应保持启用。

- **Command 显示 `{}`。** 记录的工具输入是一个空 JSON 对象。对于需要命令的工具，
  这意味着它的命令参数缺失。请检查是哪个模型和版本产生了该调用。
- **Command 显示 `(empty)` 或 `(failed to load)`。** 记录中没有可显示的输入详情，
  或无法获取它。如果会话记录中包含命令，请把这一不一致写进报告。
- **Output 显示 `[]`。** 这是记录的结果主体。在得出关于实际运行内容的结论之前，
  请另行检查该行的成功/失败指示及其输入。

对于反复出现的问题，请提供 ARTEX 版本或 commit、模型和版本，以及受影响输入与
结果的脱敏摘录。分享前请移除凭据、目标数据和其他敏感内容。

### 备份

`scripts/backup.sh` 以带时间戳的输出和轮转方式转储 Postgres 数据库
（以及可选的数据目录）：

```bash
scripts/backup.sh --with-data          # db dump + data/ archive, keep 14
scripts/backup.sh --keep 7             # db only, keep 7
```

恢复到运行中的栈：

```bash
gunzip -c backups/artex-db-<timestamp>.sql.gz | docker compose exec -T postgres \
  psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

存储的密钥（LLM API 密钥、代理和网关自定义头部、MCP 环境变量、任务凭据、通知渠道配置、
Brave/Tavily 搜索密钥、网络搜索和全局代理、自定义工具的执行规范、
捕获代理的重写规则）在数据库中用 `keys/secret.key` 中的密钥加密
（首次启动时生成，权限 0600，与 `jwt.key` 相邻）。**没有该密钥的数据库备份
无法恢复这些密钥**：请把 `keys/` 与转储一起单独备份。没有持久磁盘的部署
请设置 `ARTEX_SECRET_KEY`（32 字节，base64 或 hex，例如 `openssl rand -base64 32`）。
当数据库持有加密密钥而没有可用密钥时，ARTEX 拒绝启动。

每日 cron 示例（03:20，运维者 crontab）：

```
20 3 * * * cd /path/to/ARTEX && scripts/backup.sh --with-data >> backups/backup.log 2>&1
```

### 更新与升级

> 升级只替换程序，绝不动数据：Postgres 卷 `pgdata`、`./data`
> （流量索引、任务文件、记录）、`./keys`（`jwt.key`、`secret.key`）和 `./skills`
> 都会保留。**无需手工数据库步骤**：每次启动 ARTEX 都会应用其内嵌的
> `schema.sql` 基线，然后按顺序应用 `db/migrations/` 中任何待处理的编号迁移，
> 每条迁移各自在独立事务中执行。重启新二进制即完成升级。
> 升级前请备份 `./data`、`keys/` 和数据库。

**更新横幅（选择加入，默认关闭）**：用 `ARTEX_UPDATE_CHECK=1` 启动 ARTEX，
会向公开的 GitHub releases API 询问最新标签，最多每 24 小时一次
（在内存中缓存；失败的检查在该窗口内不会重试）。当发布版本更新时，
Web 界面会显示一个可关闭的条目，链接到 Releases。该请求只发送
`User-Agent: artex-update-check`。未设置时，ARTEX 不发送更新请求，也不显示横幅。

#### 从 2026-10-23 之前创建的克隆升级

仓库历史在那天被重写，以从 commit 元数据中移除一个个人邮箱地址。
在此之前创建的克隆无法快进，`./update.sh` 现在会停止而不是静默重建过时代码。
恢复一次，然后正常升级：

```bash
git stash                 # only if you have local changes
git fetch origin
git reset --hard origin/main
git stash pop             # only if you stashed
```

你的数据不受影响：`./data`、`pgdata` 卷和 `./skills` 不在 git 历史中。

#### 方式 1：一键更新脚本

```bash
cd ARTEX
./update.sh
```

脚本会可选地 `git pull`，然后提供 **① Docker 更新**（`docker compose build artex` →
`docker compose up -d artex`）或 **② 本地构建更新**（重建前端静态资源，
然后重新编译 `./artex`；重启进程使其生效）。

#### 方式 2：Docker（Compose 或 GHCR 镜像）

```bash
cd ARTEX
git pull
docker compose build artex
docker compose up -d artex
docker image prune -f            # optional
```

如果直接运行预构建的 `ghcr.io/baarai/artex` 容器，请拉取新标签（`docker pull
ghcr.io/baarai/artex:latest` 或固定的 `:v<version>`），并用相同的
`/app/data` 和 `/app/keys` 挂载重建容器。如果你运行的是预构建 Compose 栈，更新方式为：

```bash
docker compose -f docker-compose.ghcr.yml pull
docker compose -f docker-compose.ghcr.yml up -d
```

#### 方式 3：预构建二进制

下载新的 zip，停止旧进程，覆盖 `artex` 和 `skills/`（保留 `config.json`
和 `data/`），然后重启：

```bash
cp -r <extracted dir>/skills ./ && cp <extracted dir>/artex ./
./start.sh
```

#### 方式 4：从源码构建

```bash
git pull
cd web && npm ci && npm run build:static && cd ..
cp -r web/out server/webui/dist
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex
# restart ./start.sh
```

---

## 开发

```bash
./dev.sh    # backend(:8787) + traffic proxy(:8788) + frontend next dev(:5173) → http://localhost:5173
```

- 后端：`go run ./cmd/artex`（不带 `-tags embedui` 时前端不会内嵌）
- 前端：`cd web && npm run dev`（`/api` 被反向代理到后端，支持热重载）
- 测试：`go test ./...`
- 在本地复现快速 CI 检查：`./scripts/verify.sh`（加 `--full` 运行 `-race` 和静态 Web 构建；加 `--security` 运行 `govulncheck`）
- 安全扫描：安装 `govulncheck` 并运行 `./scripts/verify.sh --security`（CI 在每次 push 和 pull request 上运行它）
- 模拟预览（无后端）：`cd web && NEXT_PUBLIC_MOCK=1 npm run dev`

---

## 架构

ARTEX 是一个 **LLM 多智能体驱动的自主渗透测试系统**：Go 单体后端
（内嵌 Next.js 界面）+ PostgreSQL。智能体能力来自
[`norma`](https://github.com/Autumn-27/norma) SDK（`agentcore` / `tool` / `permission` / `harness` /
`memory` / `transcript`）。其核心是**双图架构**，外加两种自主机制：
**工作者之间的进程级信息交换**和**规划器的多轮共享待办清单**。

```mermaid
flowchart TB
  subgraph FE["Frontend Next.js (go:embed embedded single binary)"]
    UI["Dashboard · Tasks · Assets · Coverage graph · Traffic · Workspace · System settings"]
  end
  subgraph SRV["server (Go net/http)"]
    API["REST /api/*  JWT auth  SSE"]
    ENG["engine scheduling loop"]
    MGR["Manager  task/engine/store lifecycle"]
  end
  subgraph AG["agent (norma SDK)"]
    GO["goals  goal decomposition + scope extraction"]
    PL["planner  the planner (sole intent generator)"]
    WK["worker  executor ×N"]
    MA["mainagent  human-in-the-loop"]
  end
  subgraph DB["PostgreSQL"]
    AGRAPH["Asset graph  assets / companies / task_scope"]
    EGRAPH["Exploration graph  exploration_nodes / anchors / activity"]
  end
  subgraph SUB["Supporting subsystems"]
    PROXY["Traffic recording proxy  MITM + CA tracing"]
    GUARD["guard / intercept  tool approval gate"]
    ENR["enrich  DNS / HTTP async enrichment"]
    EXT["MCP · skills · memory · report"]
  end

  UI -->|HTTP| API
  API --> MGR --> ENG
  ENG --> PL
  ENG --> WK
  API --> MA
  API --> GO
  PL --> DB
  WK --> DB
  MA --> DB
  GO --> DB
  WK -->|"Bash / HTTP fully traced"| PROXY
  WK --> GUARD
  WK --> ENR
  PL -.-> EXT
  WK -.-> EXT
  MA -.-> EXT
```

| 层 | 职责 |
| --- | --- |
| **前端** | 通过 `go:embed` 内嵌的 Next.js 静态导出；任务、资产、探索与覆盖图、流量、人在回路的聊天 |
| **server** | `net/http` 路由、JWT 认证、SSE；`Manager` 拥有任务、引擎和数据库存储 |
| **engine** | 每任务一个 `plannerLoop` + N 个工作者 goroutine；意图认领、超时/暂停/排空 |
| **agent** | goals / planner / worker / mainagent；`ToolSet` 把双图暴露为 LLM 工具 |
| **db** | PostgreSQL 持久化（pgx）；内嵌 schema 与编号迁移在启动时应用 |
| **Supporting** | 录制型 MITM 代理、审批门、异步富化、MCP/skills/memory/report |

关于代码级地图（执行流、信任边界、决策），参见
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)；关于启动、配置优先级、
备份和密钥轮换，参见[docs/OPS.md](docs/OPS.md)。

---

## 安全

请通过 GitHub Security Advisories 私下报告漏洞；参见
[SECURITY.md](SECURITY.md)。

运维安全属性：

- **静态密钥**：LLM 密钥/代理/网关头部、MCP 环境变量、任务凭据、通知配置、
  搜索密钥、代理、自定义工具执行规范、捕获代理重写规则和流量证据快照
  都使用 `keys/secret.key`（或 `ARTEX_SECRET_KEY`）以 AES-256-GCM 加密。
  当存在加密数据而没有可用密钥时，ARTEX 拒绝启动。
- **首次运行认领**：`/setup` 需要启动时打印的一次性令牌；界面默认绑定到
  `127.0.0.1`。
- **登录保护**：每个客户端 IP 每分钟 10 次尝试，配合 `ARTEX_TRUSTED_PROXIES`
  在反向代理后正确归因客户端。
- **不可信工具输出**：默认对每个智能体都框定为数据（提示注入边界）。
- **发布完整性**：发布归档带有 SHA-256 校验和、CycloneDX SBOM 和
  GitHub 构建来源证明。

---

## 关于本项目

本仓库是 ARTEX 的积极维护的社区延续版本，最初由 [Autumn-27](https://github.com/Autumn-27) 开发。
它以自己的特性和修复与原版分道扬镳，记录在 [CHANGELOG.md](CHANGELOG.md) 中，
使用相同的 AGPL-3.0 许可证。原仓库已不再公开，因此链接指向作者主页。

---

## 参考与先行工作

- [Cairn](https://github.com/oritera/Cairn)
- 审批详情 UI 受 [AegisHook](https://github.com/RuoJi6/AegisHook) 启发

---

## 许可证与免责声明

### 开源许可证

本项目采用 **GNU Affero General Public License v3.0（AGPL-3.0）** 授权；
完整条款见 [LICENSE](LICENSE) 文件。

任何人都可以使用、修改和分发本项目，但**衍生作品也必须在 AGPL-3.0 下开源**；
特别是，**如果你修改本项目并通过网络向用户提供（例如作为在线服务），
你必须向这些用户提供相应的完整源代码**。

> **重要**：开源许可证不限制软件的使用方式。下面的使用限制和免责声明
> 是来自维护者的附加条款。

**ARTEX 是一个攻防安全工具。只对你的系统、或你被明确授权测试的系统使用它
（你自己的实验环境、你所在组织的资产，或漏洞赏金/漏洞披露项目在其公布范围
和交战规则内的目标）。任何未经授权的使用都违反这些条款。**

### 允许的使用

- 阅读、学习和研究本项目的源代码；
- 对你自己的系统或隔离的实验环境运行它；
- 对已授权的漏洞赏金/漏洞披露目标运行它，且在其公布的范围和交战规则之内；
- 学术研究和代码审查。

### 禁止的行为

- 在其所有者明确授权的情况下，扫描、探测、利用或攻击任何网站、在线服务
  或联网系统；
- 在项目公布范围之外测试，或违反其交战规则；
- 非法入侵、数据窃取、勒索、拒绝服务，或任何破坏性或犯罪活动；
- 任何违反你所在国家或地区法律法规的使用。

### 合规责任

用户必须遵守其所在国家或地区关于网络安全、数据保护和计算机犯罪的所有法律法规。
**使用本工具产生的一切法律后果和责任由用户承担。**

### 免责声明

本项目按"原样"提供，不附带任何明示或暗示的保证。作者和贡献者对因使用本工具
（无论使用是否正确）造成的任何直接或间接损失、数据丢失、系统损坏或法律纠纷
概不负责。**下载、安装或使用本项目即表示你已阅读、理解并同意上述所有条款。**
