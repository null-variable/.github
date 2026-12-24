<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-light.svg">
    <img alt="null-variable: a value that can become anything" src="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-light.svg" width="100%">
  </picture>

  <h3>We are <code>null-variable</code>: a variable that can become any value.</h3>

  <p>
    <b>English</b> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.ko.md">한국어</a> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.ja.md">日本語</a>
  </p>
</div>

---

## About

A variable declared as `null` has no type or value yet. It can become anything.
null-variable is an open source organization that works the same way: we do not limit ourselves to one domain or one stack. We pick a problem, choose the tools that fit it, and build open source software we would run in production ourselves.

**How we build**

- **Correctness first**: behavior is pinned by tests, golden files and fuzzing before it is optimized.
- **Explicit over clever**: boring, readable code and documented contracts between components.
- **Open by default**: code, design documents and discussions happen in public, under OSI-approved licenses.

## Projects

| Project | What it is | Repositories | Status |
|---|---|---|---|
| **[Proxelo](#proxelo)** | Web server, reverse proxy and load balancer managed through an API and a web UI | [`proxelo`](https://github.com/null-variable/proxelo) · [`proxelo-proxy`](https://github.com/null-variable/proxelo-proxy) · [`proxelo-api`](https://github.com/null-variable/proxelo-api) | Early development |
| **[Gridly](#gridly)** | Desktop database manager for schema browsing and query writing | [`gridly`](https://github.com/null-variable/gridly) | v0.1 |
| **[React2AP](#react2ap)** | Build audio plugins (VST3, AU, CLAP) with a React UI | [`React2AP`](https://github.com/null-variable/React2AP) · [`React2AP-core`](https://github.com/null-variable/React2AP-core) | Early development |
| **[null-term](#null-term)** | GPU-native terminal with an agent workspace and built-in MCP | [`null-term`](https://github.com/null-variable/null-term) | Early development |
| **[docs-binder](#docs-binder)** | Fast document app for docx, hwp, xlsx, pptx, pdf and Markdown with built-in MCP | [`docs-binder`](https://github.com/null-variable/docs-binder) | Early development |

More projects are on the way. Watch this organization or browse [all repositories](https://github.com/orgs/null-variable/repositories).

### Proxelo

Proxelo keeps nginx routing semantics, replaces config files with an API, and simulates every change before it goes live.

| Repository | Language | Role | CI |
|---|---|---|---|
| [`proxelo`](https://github.com/null-variable/proxelo) | Go · TypeScript | Control plane: REST API, web UI, SQLite, ACME, snapshot compiler | [![ci](https://github.com/null-variable/proxelo/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo/actions/workflows/ci.yml) |
| [`proxelo-proxy`](https://github.com/null-variable/proxelo-proxy) | Rust | Data plane: HTTP/1.1, HTTP/2, TLS, proxying from the active snapshot | [![ci](https://github.com/null-variable/proxelo-proxy/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo-proxy/actions/workflows/ci.yml) |
| [`proxelo-api`](https://github.com/null-variable/proxelo-api) | Protobuf | Snapshot and distribution protocol shared by both | [![ci](https://github.com/null-variable/proxelo-api/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo-api/actions/workflows/ci.yml) |

<details>
<summary>Architecture and features</summary>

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

- **nginx semantics, no config files**: sites and routes follow nginx `server_name` and `location` order, with `rewrite`, `try_files`, `error_page` and `log_format`.
- **Revisions, not reloads**: every change compiles into a revision and is stored only after the proxy engine dry-loads it. `POST /api/v1/simulate` shows where a request will go before you apply.
- **Keeps serving**: when the control plane is down, the proxy keeps serving its last-known-good snapshot.
- **Zero-alloc hot path**: no `unsafe` in the data plane, zero allocations per request on a warm connection (enforced by a test), and fuzzed codecs.
- **Built-in operations**: ACME issuance and renewal (HTTP-01, TLS-ALPN-01), round robin, least_conn and passive health, CEL route conditions, Prometheus metrics.

</details>

### Gridly

Gridly is a desktop database manager built with Tauri 2 (Rust) and React. PostgreSQL is supported first; database differences stay inside a `Driver` trait, so a new driver needs no UI changes.

| Repository | Language | Role |
|---|---|---|
| [`gridly`](https://github.com/null-variable/gridly) | Rust · TypeScript | Desktop app: `gridly-core` driver crate and React frontend |

<details>
<summary>Architecture and features</summary>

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

- **Schema tree**: databases, schemas, tables, views, materialized views, functions and sequences, down to columns, indexes and constraints.
- **SQL editor**: CodeMirror with PostgreSQL highlighting and completion, run all or only the selection, multi-statement scripts and server notices.
- **Large results**: server-side cursor fetches 100 rows at a time as you scroll; cancel a running query and keep the connection.
- **Clear errors**: SQLSTATE, detail and hint, with the error position underlined in the editor.
- **Safe credentials**: passwords live only in the OS keyring; query history stays in a local SQLite database.

</details>

### React2AP

React2AP (React To AudioPlugin) lets you write an audio plugin UI in React and ship it as VST3, Audio Unit or CLAP.

| Repository | Language | Role | CI |
|---|---|---|---|
| [`React2AP`](https://github.com/null-variable/React2AP) | TypeScript | JS SDK (`@react2ap/sdk`), CLI and templates | [![ci](https://github.com/null-variable/React2AP/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/React2AP/actions/workflows/ci.yml) |
| [`React2AP-core`](https://github.com/null-variable/React2AP-core) | C++ | Engine: plugin formats, core DSP blocks and WebView bridge | [![ci](https://github.com/null-variable/React2AP-core/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/React2AP-core/actions/workflows/ci.yml) |

<details>
<summary>Architecture and features</summary>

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

- **Declared in TypeScript**: parameters and the audio graph live in `plugin.config.ts`; the CLI checks them and compiles them to `graph.json`.
- **No C++ to write**: the prebuilt engine runs the graph, with 50+ blocks such as filters, EQ, dynamics, reverb, oscillators and a sampler.
- **One CLI**: `react2ap dev` for a live preview, `test` for sound, latency and state checks, `build` for CLAP, VST3, AU and AUv3 bundles.
- **Current limit**: the WebView screen works on macOS only so far.

</details>

### null-term

null-term is a GPU-native, AI-ready terminal built with [GPUI](https://www.gpui.rs) in Rust.

| Repository | Language | Role | CI |
|---|---|---|---|
| [`null-term`](https://github.com/null-variable/null-term) | Rust | Desktop app: terminal, agent workspace and MCP server | [![ci](https://github.com/null-variable/null-term/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/null-term/actions/workflows/ci.yml) |

- **Fast and light**: renders straight to the GPU, with no WebView or Electron.
- **Agent workspace**: runs CLI agents (Claude Code, Codex, Gemini, …) in panes, tracks their state and notifies you when they need you.
- **Built-in MCP server**: agents can read panes and run commands under your permission policy.
- **Remote and files**: SSH and Teleport hosts and an SFTP and FTP/FTPS file panel in one app.

<details>
<summary>Architecture and features</summary>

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

**Works today**

- Sessions live in a separate mux process and survive up to 60 seconds without a GUI, so a restarted GUI can attach again.
- Tabs, panes, multiple windows, scrollback search, themes and a command palette.
- SSH hosts from the settings and `~/.ssh/config`.

**In development**

- MCP server, Agent Panel, agent status, file panel (SFTP, FTP), Teleport and port forwarding.

</details>

### docs-binder

docs-binder is a fast, cross-platform document app built with [GPUI](https://www.gpui.rs) in Rust.

| Repository | Language | Role | CI |
|---|---|---|---|
| [`docs-binder`](https://github.com/null-variable/docs-binder) | Rust | Desktop app: document editing, format codecs and MCP server | [![ci](https://github.com/null-variable/docs-binder/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/docs-binder/actions/workflows/ci.yml) |

- **One app for office documents**: docx, hwp, hwpx, xlsx, xls, csv, pptx, ppt, pdf and Markdown on macOS, Windows and Linux.
- **Faithful round-trip**: saves only what you changed, so the rest of the file stays as it was.
- **AI through MCP**: MCP clients can read, search and edit open documents, and every AI change is a suggestion you apply or ignore.
- **Protected documents**: an optional self-hosted server can make certain documents open only through your organization.

<details>
<summary>Architecture and features</summary>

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

**Works today**

- Edits docx and hwpx, and saves by rewriting only the paragraphs that changed.
- Opens xlsx workbooks as a grid, calculates formulas and saves changed cells. Views pdf files.
- MCP tools read and edit docx and hwpx, and can propose change sets to review.
- Recovers unsaved changes after a crash.

**In development**

- hwp, xls, csv, pptx, ppt and Markdown, and the server for protected documents.

</details>

## Contributing

- Report bugs and ideas in each repository's Issues. Read [CONTRIBUTING](https://github.com/null-variable/.github/blob/main/CONTRIBUTING.md) before you start.
- Report security vulnerabilities privately as described in [SECURITY](https://github.com/null-variable/.github/blob/main/SECURITY.md), not in public issues.
- Issues and pull requests are welcome in English, 한국어, 中文 or 日本語.

<div align="center">
  <sub>Owner · <a href="https://github.com/th-release">cth.release</a></sub>
</div>
