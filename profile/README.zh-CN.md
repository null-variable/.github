<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-light.svg">
    <img alt="null-variable: a value that can become anything" src="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-light.svg" width="100%">
  </picture>

  <h3>我们是 <code>null-variable</code>：一个可以变成任何值的变量。</h3>

  <p>
    <a href="https://github.com/null-variable">English</a> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.ko.md">한국어</a> ·
    <b>简体中文</b> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.ja.md">日本語</a>
  </p>
</div>

---

## 关于我们

声明为 `null` 的变量还没有类型，也没有值，所以它可以成为任何东西。
null-variable 也是如此：我们不局限于某一个领域或技术栈。我们选定问题，挑选适合它的工具，构建我们自己也愿意在生产环境中运行的开源软件。

**我们的构建方式**

- **正确性优先**：在优化之前，先用测试、golden 文件和 fuzzing 固定行为。
- **明确胜于取巧**：偏好朴素易读的代码，以及有文档记录的组件间契约。
- **默认公开**：代码、设计文档和讨论都在公开环境中进行，并采用 OSI 认可的许可证。

## 项目

| 项目 | 简介 | 仓库 | 状态 |
|---|---|---|---|
| **[Proxelo](#proxelo)** | 通过 API 和 Web UI 管理的 Web 服务器、反向代理和负载均衡器 | [`proxelo`](https://github.com/null-variable/proxelo) · [`proxelo-proxy`](https://github.com/null-variable/proxelo-proxy) · [`proxelo-api`](https://github.com/null-variable/proxelo-api) | 早期开发 |
| **[Gridly](#gridly)** | 让浏览表结构和编写查询更轻松的桌面数据库管理工具 | [`gridly`](https://github.com/null-variable/gridly) | v0.1 |
| **[React2AP](#react2ap)** | 用 React 界面构建音频插件（VST3、AU、CLAP） | [`React2AP`](https://github.com/null-variable/React2AP) · [`React2AP-core`](https://github.com/null-variable/React2AP-core) | 早期开发 |
| **[null-term](#null-term)** | 内置智能体工作区和 MCP 的 GPU 原生终端 | [`null-term`](https://github.com/null-variable/null-term) | 早期开发 |
| **[docs-binder](#docs-binder)** | 支持 docx、hwp、xlsx、pptx、pdf 和 Markdown 并内置 MCP 的文档应用 | [`docs-binder`](https://github.com/null-variable/docs-binder) | 早期开发 |

更多项目正在筹备中。欢迎关注本组织，或浏览[全部仓库](https://github.com/orgs/null-variable/repositories)。

### Proxelo

Proxelo 保留 nginx 的路由语义，用 API 取代配置文件，并在每次变更生效前进行模拟验证。

| 仓库 | 语言 | 职责 | CI |
|---|---|---|---|
| [`proxelo`](https://github.com/null-variable/proxelo) | Go · TypeScript | 控制平面：REST API、Web UI、SQLite、ACME、快照编译器 | [![ci](https://github.com/null-variable/proxelo/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo/actions/workflows/ci.yml) |
| [`proxelo-proxy`](https://github.com/null-variable/proxelo-proxy) | Rust | 数据平面：基于当前快照处理 HTTP/1.1、HTTP/2、TLS 和代理 | [![ci](https://github.com/null-variable/proxelo-proxy/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo-proxy/actions/workflows/ci.yml) |
| [`proxelo-api`](https://github.com/null-variable/proxelo-api) | Protobuf | 两个进程共享的快照与分发协议 | [![ci](https://github.com/null-variable/proxelo-api/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo-api/actions/workflows/ci.yml) |

<details>
<summary>架构与主要特性</summary>

```mermaid
flowchart LR
  user([API / Web UI]) -->|REST| control
  subgraph control[proxelo · Go]
    store[(SQLite)] --> compile[compile → snapshot]
    sim[dry-load / simulate]
  end
  compile -->|gRPC DistributionService.Sync| proxy
  subgraph proxy[proxelo-proxy · Rust]
    lkg[(last-known-good)] --> serve[HTTP/1.1 · HTTP/2 · TLS]
  end
  clients([clients]) --> serve --> upstreams([upstreams])
```

- **nginx 语义，无需配置文件**：站点和路由遵循 nginx 的 `server_name` 与 `location` 匹配顺序，支持 `rewrite`、`try_files`、`error_page` 和 `log_format`。
- **以修订版本代替重载**：每次变更都会编译为一个修订版本，并且只有在代理引擎 dry-load 成功后才会保存。可以用 `POST /api/v1/simulate` 在应用前查看请求的去向。
- **持续服务**：控制平面宕机时，代理会继续使用最后一个可用（last-known-good）快照处理流量。
- **零分配请求路径**：数据平面不使用 `unsafe`，通过测试保证热连接上每个请求零分配，并对编解码器进行 fuzzing。
- **内置运维能力**：ACME 自动签发与续期（HTTP-01、TLS-ALPN-01）、round robin、least_conn 与被动健康检查、CEL 路由条件、Prometheus 指标。

</details>

### Gridly

Gridly 是用 Tauri 2（Rust）和 React 构建的桌面数据库管理工具。首先支持 PostgreSQL，各数据库之间的差异都封装在 `Driver` trait 中，新增驱动无需修改界面代码。

| 仓库 | 语言 | 职责 |
|---|---|---|
| [`gridly`](https://github.com/null-variable/gridly) | Rust · TypeScript | 桌面应用：`gridly-core` 驱动 crate 与 React 前端 |

<details>
<summary>架构与主要特性</summary>

```mermaid
flowchart LR
  ui[React UI] -->|Tauri commands| app[gridly · Tauri app]
  app --> manager
  subgraph core[gridly-core · Rust]
    manager[connection manager] --> driver[Driver trait] --> pgd[PostgreSQL driver]
    manager --> store[(SQLite: profiles, history)]
    manager --> secrets[secrets]
  end
  secrets --> keyring[(OS keyring)]
  pgd --> pg[(PostgreSQL)]
```

- **结构树**：数据库、模式、表、视图、物化视图、函数、序列，直到列、索引和约束。
- **SQL 编辑器**：基于 CodeMirror 的 PostgreSQL 语法高亮与自动补全，可执行全部或仅执行选中部分，支持多语句脚本并显示服务器通知。
- **轻松处理大结果集**：通过服务器端游标随滚动每次获取 100 行；取消正在执行的查询后仍可复用连接。
- **清晰的错误信息**：显示 SQLSTATE、详情和提示，并在编辑器中用下划线标出错误位置。
- **安全的凭据**：密码只保存在操作系统密钥环（keyring）中，查询历史保存在本地 SQLite。

</details>

### React2AP

React2AP（React To AudioPlugin）让你用 React 编写音频插件界面，并以 VST3、Audio Unit 或 CLAP 格式发布。

| 仓库 | 语言 | 职责 | CI |
|---|---|---|---|
| [`React2AP`](https://github.com/null-variable/React2AP) | TypeScript | JS SDK（`@react2ap/sdk`）、CLI 和模板 | [![ci](https://github.com/null-variable/React2AP/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/React2AP/actions/workflows/ci.yml) |
| [`React2AP-core`](https://github.com/null-variable/React2AP-core) | C++ | 引擎：插件格式、核心 DSP 模块和 WebView 桥接 | [![ci](https://github.com/null-variable/React2AP-core/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/React2AP-core/actions/workflows/ci.yml) |

<details>
<summary>架构与主要特性</summary>

```mermaid
flowchart LR
  config[plugin.config.ts] --> cli[react2ap CLI]
  screen[React screen] --> cli
  engine[React2AP-core · prebuilt C++ engine] --> cli
  cli -->|graph.json + screen + engine| bundle
  subgraph bundle[plugin bundle]
    web[WebView screen] <-->|bridge| audio[audio engine]
  end
  bundle --> daw([DAW: CLAP · VST3 · AU · AUv3])
```

- **用 TypeScript 声明**：在 `plugin.config.ts` 中编写参数和音频图，CLI 会检查并编译为 `graph.json`。
- **无需编写 C++**：预构建引擎运行音频图，提供滤波器、EQ、动态处理、混响、振荡器、采样器等 50 多个模块。
- **一个 CLI**：`react2ap dev` 实时预览，`test` 检查声音、延迟和状态，`build` 生成 CLAP、VST3、AU 和 AUv3 插件包。
- **当前限制**：WebView 界面目前仅支持 macOS。

</details>

### null-term

null-term 是用 Rust 和 [GPUI](https://www.gpui.rs) 构建的 GPU 原生、面向 AI 的终端。

| 仓库 | 语言 | 职责 | CI |
|---|---|---|---|
| [`null-term`](https://github.com/null-variable/null-term) | Rust | 桌面应用：终端、智能体工作区和 MCP 服务器 | [![ci](https://github.com/null-variable/null-term/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/null-term/actions/workflows/ci.yml) |

- **快速轻量**：直接在 GPU 上渲染，不使用 WebView 或 Electron。
- **智能体工作区**：在窗格中运行 CLI 智能体（Claude Code、Codex、Gemini 等），跟踪其状态，并在需要你处理时发出通知。
- **内置 MCP 服务器**：智能体可以在你的权限策略范围内读取窗格并执行命令。
- **远程与文件**：在一个应用中使用 SSH、Teleport 主机以及 SFTP、FTP/FTPS 文件面板。

<details>
<summary>架构与主要特性</summary>

```mermaid
flowchart LR
  subgraph gui[GUI process · GPUI]
    window[windows, tabs, panes] --> view[terminal_view]
  end
  view <-->|local socket · mux_protocol| mux
  subgraph server[mux process]
    mux[sessions] --> term[term · terminal state]
    mux --> pty[pty]
  end
  pty --> programs([shells · ssh · CLI agents])
```

**目前可用**

- 会话位于独立的 mux 进程中，没有 GUI 时最多保留 60 秒，重新启动的 GUI 可以再次连接。
- 标签页、窗格、多窗口、回滚搜索、主题和命令面板。
- 连接设置和 `~/.ssh/config` 中的 SSH 主机。

**开发中**

- MCP 服务器、Agent Panel、智能体状态、文件面板（SFTP、FTP）、Teleport 和端口转发。

</details>

### docs-binder

docs-binder 是用 Rust 和 [GPUI](https://www.gpui.rs) 构建的快速跨平台文档应用。

| 仓库 | 语言 | 职责 | CI |
|---|---|---|---|
| [`docs-binder`](https://github.com/null-variable/docs-binder) | Rust | 桌面应用：文档编辑、格式编解码器和 MCP 服务器 | [![ci](https://github.com/null-variable/docs-binder/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/docs-binder/actions/workflows/ci.yml) |

- **一个应用处理办公文档**：在 macOS、Windows 和 Linux 上处理 docx、hwp、hwpx、xlsx、xls、csv、pptx、ppt、pdf 和 Markdown。
- **保真保存**：只保存你修改过的部分，文件的其余内容保持原样。
- **通过 MCP 接入 AI**：MCP 客户端可以读取、搜索和编辑已打开的文档，AI 的每一处修改都是可以应用或忽略的建议。
- **受保护的文档**：可选的自托管服务器可以让特定文档只能在你的组织内打开。

<details>
<summary>架构与主要特性</summary>

```mermaid
flowchart LR
  user([user]) --> workspace[workspace · GPUI]
  ai([MCP client]) --> mcp[mcp-server]
  workspace --> commands
  mcp --> commands[commands]
  commands --> engine[engine · undo, change sets] --> model[document model]
  commands --> codecs[codecs · docx, hwpx]
  codecs --> model
  workspace --> sheets[codec-xlsx · calc]
  workspace --> pdf[codec-pdf · pdfium]
  workspace --> draw[layout · raster]
```

**目前可用**

- 编辑 docx 和 hwpx，保存时只重写修改过的段落。
- 以表格形式打开 xlsx，计算公式并保存修改过的单元格。可查看 pdf。
- MCP 工具可读取和编辑 docx 与 hwpx，并可提出供审阅的变更集。
- 崩溃后恢复未保存的更改。

**开发中**

- hwp、xls、csv、pptx、ppt 和 Markdown 支持，以及用于受保护文档的服务器。

</details>

## 参与贡献

- 请在各仓库的 Issues 中提交 bug 和建议。开始之前请阅读 [CONTRIBUTING](https://github.com/null-variable/.github/blob/main/CONTRIBUTING.zh-CN.md)。
- 安全漏洞请按照 [SECURITY](https://github.com/null-variable/.github/blob/main/SECURITY.zh-CN.md) 中的流程私下报告，不要提交公开 issue。
- Issue 和 PR 可以使用 English、한국어、中文 或 日本語。

<div align="center">
  <sub>Owner · <a href="https://github.com/th-release">cth.release</a></sub>
</div>
