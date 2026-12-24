<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-light.svg">
    <img alt="null-variable: a value that can become anything" src="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-light.svg" width="100%">
  </picture>

  <h3>저희는 어떤 값으로도 바뀔 수 있는 <code>null-variable</code> 입니다.</h3>

  <p>
    <a href="https://github.com/null-variable">English</a> ·
    <b>한국어</b> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.ja.md">日本語</a>
  </p>
</div>

---

## 소개

`null`로 선언된 변수에는 아직 타입도 값도 없습니다. 그래서 무엇이든 될 수 있습니다.
null-variable도 마찬가지입니다. 하나의 분야나 기술 스택에 묶이지 않고, 문제를 고르고, 그 문제에 맞는 도구를 골라, 우리가 직접 운영 환경에서 쓸 만한 오픈소스 소프트웨어를 만듭니다.

**만드는 방식**

- **정확성 먼저**: 최적화하기 전에 테스트, golden 파일, fuzzing으로 동작을 고정합니다.
- **영리함보다 명시성**: 읽기 쉬운 평범한 코드와, 문서로 남긴 컴포넌트 간 계약을 선호합니다.
- **기본은 공개**: 코드, 설계 문서, 논의를 OSI 승인 라이선스로 공개합니다.

## 프로젝트

| 프로젝트 | 설명 | 저장소 | 상태 |
|---|---|---|---|
| **[Proxelo](#proxelo)** | API와 웹 UI로 관리하는 웹 서버, 리버스 프록시, 로드 밸런서 | [`proxelo`](https://github.com/null-variable/proxelo) · [`proxelo-proxy`](https://github.com/null-variable/proxelo-proxy) · [`proxelo-api`](https://github.com/null-variable/proxelo-api) | 초기 개발 |
| **[Gridly](#gridly)** | 스키마 탐색과 쿼리 작성을 쉽게 해주는 데스크톱 DB 매니저 | [`gridly`](https://github.com/null-variable/gridly) | v0.1 |
| **[React2AP](#react2ap)** | React UI로 오디오 플러그인(VST3, AU, CLAP)을 만드는 도구 | [`React2AP`](https://github.com/null-variable/React2AP) · [`React2AP-core`](https://github.com/null-variable/React2AP-core) | 초기 개발 |
| **[null-term](#null-term)** | 에이전트 워크스페이스와 MCP를 내장한 GPU 네이티브 터미널 | [`null-term`](https://github.com/null-variable/null-term) | 초기 개발 |
| **[docs-binder](#docs-binder)** | docx, hwp, xlsx, pptx, pdf, Markdown을 다루는 MCP 내장 문서 앱 | [`docs-binder`](https://github.com/null-variable/docs-binder) | 초기 개발 |

더 많은 프로젝트를 준비하고 있습니다. 이 조직을 Watch하거나 [전체 저장소](https://github.com/orgs/null-variable/repositories)를 둘러보세요.

### Proxelo

nginx의 라우팅 의미를 그대로 가져오고, 설정은 파일 대신 API로 다루며, 적용 전에 시뮬레이션으로 검증합니다.

| 저장소 | 언어 | 역할 | CI |
|---|---|---|---|
| [`proxelo`](https://github.com/null-variable/proxelo) | Go · TypeScript | 컨트롤 플레인: REST API, 웹 UI, SQLite, ACME, 스냅샷 컴파일러 | [![ci](https://github.com/null-variable/proxelo/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo/actions/workflows/ci.yml) |
| [`proxelo-proxy`](https://github.com/null-variable/proxelo-proxy) | Rust | 데이터 플레인: 활성 스냅샷으로 HTTP/1.1, HTTP/2, TLS, 프록시 처리 | [![ci](https://github.com/null-variable/proxelo-proxy/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo-proxy/actions/workflows/ci.yml) |
| [`proxelo-api`](https://github.com/null-variable/proxelo-api) | Protobuf | 두 프로세스가 공유하는 스냅샷·배포 프로토콜 | [![ci](https://github.com/null-variable/proxelo-api/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo-api/actions/workflows/ci.yml) |

<details>
<summary>아키텍처와 주요 기능</summary>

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

- **nginx 규칙, 설정 파일 없음**: 사이트와 라우트는 nginx의 `server_name`·`location` 순서를 따르고, `rewrite`, `try_files`, `error_page`, `log_format`을 지원합니다.
- **리로드 대신 리비전**: 모든 변경은 리비전으로 컴파일되고, 프록시 엔진으로 dry-load한 뒤에만 저장됩니다. `POST /api/v1/simulate`로 요청이 어디로 가는지 적용 전에 확인할 수 있습니다.
- **멈추지 않는 서빙**: 컨트롤 플레인이 내려가도 프록시는 last-known-good 스냅샷으로 트래픽을 계속 처리합니다.
- **할당 없는 요청 경로**: 데이터 플레인은 `unsafe`를 쓰지 않고, warm 커넥션에서 요청당 할당 0을 테스트로 강제하며, 코덱은 fuzzing합니다.
- **운영 기능 내장**: ACME 자동 발급·갱신(HTTP-01, TLS-ALPN-01), round robin·least_conn·passive health, CEL 라우트 조건, Prometheus 메트릭.

</details>

### Gridly

Tauri 2(Rust)와 React로 만든 데스크톱 DB 매니저입니다. 1차 지원 DB는 PostgreSQL이고, DB별 차이는 `Driver` 트레이트 안에 두어 새 드라이버를 추가해도 화면 코드는 바뀌지 않습니다.

| 저장소 | 언어 | 역할 |
|---|---|---|
| [`gridly`](https://github.com/null-variable/gridly) | Rust · TypeScript | 데스크톱 앱: `gridly-core` 드라이버 크레이트와 React 프론트엔드 |

<details>
<summary>아키텍처와 주요 기능</summary>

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

- **스키마 트리**: 데이터베이스, 스키마, 테이블, 뷰, 구체화 뷰, 함수, 시퀀스부터 컬럼, 인덱스, 제약조건까지.
- **SQL 편집기**: CodeMirror 기반 PostgreSQL 문법 강조·자동완성, 전체 또는 선택 영역 실행, 여러 문장 스크립트와 서버 알림 표시.
- **큰 결과도 가볍게**: 서버 쪽 커서로 스크롤할 때마다 100행씩 가져오고, 실행 중인 쿼리를 취소해도 연결을 재사용합니다.
- **읽기 쉬운 오류**: SQLSTATE, 상세, 힌트를 보여 주고 오류 위치를 편집기에 밑줄로 표시합니다.
- **안전한 자격 증명**: 비밀번호는 OS 보안 저장소(keyring)에만 두고, 쿼리 기록은 로컬 SQLite에 저장합니다.

</details>

### React2AP

React2AP(React To AudioPlugin)는 오디오 플러그인 UI를 React로 작성해 VST3, Audio Unit, CLAP으로 배포할 수 있게 합니다.

| 저장소 | 언어 | 역할 | CI |
|---|---|---|---|
| [`React2AP`](https://github.com/null-variable/React2AP) | TypeScript | JS SDK(`@react2ap/sdk`), CLI, 템플릿 | [![ci](https://github.com/null-variable/React2AP/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/React2AP/actions/workflows/ci.yml) |
| [`React2AP-core`](https://github.com/null-variable/React2AP-core) | C++ | 엔진: 플러그인 포맷, 코어 DSP 블록, WebView 브리지 | [![ci](https://github.com/null-variable/React2AP-core/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/React2AP-core/actions/workflows/ci.yml) |

<details>
<summary>아키텍처와 주요 기능</summary>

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

- **TypeScript로 선언**: 파라미터와 오디오 그래프를 `plugin.config.ts`에 적으면 CLI가 검사하고 `graph.json`으로 컴파일합니다.
- **C++ 작성 불필요**: 미리 빌드된 엔진이 그래프를 실행합니다. 필터, EQ, 다이내믹스, 리버브, 오실레이터, 샘플러 등 50개 이상의 블록이 있습니다.
- **CLI 하나로**: `react2ap dev`로 실시간 미리보기, `test`로 소리·지연·상태 검사, `build`로 CLAP, VST3, AU, AUv3 번들을 만듭니다.
- **현재 제한**: WebView 화면은 아직 macOS에서만 동작합니다.

</details>

### null-term

[GPUI](https://www.gpui.rs)(Rust)로 만드는 GPU 네이티브, AI 친화 터미널입니다.

| 저장소 | 언어 | 역할 | CI |
|---|---|---|---|
| [`null-term`](https://github.com/null-variable/null-term) | Rust | 데스크톱 앱: 터미널, 에이전트 워크스페이스, MCP 서버 | [![ci](https://github.com/null-variable/null-term/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/null-term/actions/workflows/ci.yml) |

- **빠르고 가벼움**: WebView나 Electron 없이 GPU로 바로 렌더링합니다.
- **에이전트 워크스페이스**: CLI 에이전트(Claude Code, Codex, Gemini 등)를 pane에서 실행하고, 상태를 추적하고, 확인이 필요할 때 알려 줍니다.
- **내장 MCP 서버**: 에이전트가 사용자의 권한 정책 안에서 pane을 읽고 명령을 실행합니다.
- **원격과 파일**: SSH·Teleport 호스트와 SFTP·FTP/FTPS 파일 패널을 한 앱에서 씁니다.

<details>
<summary>아키텍처와 주요 기능</summary>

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

**지금 되는 것**

- 세션이 별도 mux 프로세스에 있어 GUI가 없어도 60초까지 유지되고, 다시 켠 GUI가 이어서 연결합니다.
- 탭, pane, 여러 창, 스크롤백 검색, 테마, 명령 팔레트.
- 설정과 `~/.ssh/config`에 있는 SSH 호스트 접속.

**개발 중**

- MCP 서버, Agent Panel, 에이전트 상태 표시, 파일 패널(SFTP, FTP), Teleport, 포트 포워딩.

</details>

### docs-binder

[GPUI](https://www.gpui.rs)(Rust)로 만드는 빠른 크로스플랫폼 문서 앱입니다.

| 저장소 | 언어 | 역할 | CI |
|---|---|---|---|
| [`docs-binder`](https://github.com/null-variable/docs-binder) | Rust | 데스크톱 앱: 문서 편집, 포맷 코덱, MCP 서버 | [![ci](https://github.com/null-variable/docs-binder/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/docs-binder/actions/workflows/ci.yml) |

- **오피스 문서를 한 앱에서**: macOS, Windows, Linux에서 docx, hwp, hwpx, xlsx, xls, csv, pptx, ppt, pdf, Markdown을 다룹니다.
- **원본 보존 저장**: 바꾼 부분만 저장하므로 나머지는 원래 파일 그대로 남습니다.
- **MCP로 AI 연동**: MCP 클라이언트가 열린 문서를 읽고, 검색하고, 편집합니다. AI의 모든 변경은 적용하거나 무시할 수 있는 제안입니다.
- **보호 문서**: 선택형 자체 호스팅 서버로 특정 문서를 조직 안에서만 열리게 할 수 있습니다.

<details>
<summary>아키텍처와 주요 기능</summary>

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

**지금 되는 것**

- docx와 hwpx를 편집하고, 바뀐 문단만 다시 써서 저장합니다.
- xlsx를 표로 열어 수식을 계산하고 바뀐 셀을 저장합니다. pdf는 볼 수 있습니다.
- MCP 도구로 docx와 hwpx를 읽고 편집하며, 검토할 변경 묶음을 제안할 수 있습니다.
- 비정상 종료 후 저장하지 않은 변경을 복구합니다.

**개발 중**

- hwp, xls, csv, pptx, ppt, Markdown 지원과 보호 문서용 서버.

</details>

## 기여

- 버그와 제안은 각 저장소의 Issues로 받습니다. 시작 전에 [CONTRIBUTING](https://github.com/null-variable/.github/blob/main/CONTRIBUTING.ko.md)을 읽어 주세요.
- 보안 취약점은 공개 이슈 대신 [SECURITY](https://github.com/null-variable/.github/blob/main/SECURITY.ko.md)의 절차로 알려 주세요.
- Issue와 PR은 English, 한국어, 中文, 日本語 모두 환영합니다.

<div align="center">
  <sub>Owner · <a href="https://github.com/th-release">cth.release</a></sub>
</div>
