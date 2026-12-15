# 供应链与依赖

基准提交 [`37498c82d828f00a3c81211ae6f0ae5fa859e984`](https://github.com/Silver-cybersec/Decepticon/commit/37498c82d828f00a3c81211ae6f0ae5fa859e984)。
OSV、PyPI 与安装脚本字节比对完成于 2026-12-15 20:19–20:20 香港时间（Asia/Hong_Kong，UTC+8）。
未安装依赖，未构建镜像，未拉取镜像层。层内容未核实，不能写成已确认安全。

结论用语只使用：未发现问题、可疑、已确认、未核实。

## （a）–（h）结论

| 项 | 结论 | 证据与范围 |
| --- | --- | --- |
| （a）清单与 lock，含间接依赖 | 未发现问题（清单存在） | Python：根 `uv.lock`（198 个带版本的包，含工作区包）以及 `pyproject.toml`、`packages/*/pyproject.toml`。Go：`clients/launcher/go.mod` 与 `go.sum`。Rust：六个 `Cargo.lock`（`runtime/quantum-agent`、`runtime/sandbox-web`、`runtime/sandbox-scanner`、`benchmark/agent-runtime`、`tests/agent_parity/rust`、`tests/llm_http/rust`）。npm：根 `package-lock.json`（含 workspace `@decepticon/cli`）与 `telemetry-gateway/package-lock.json`。未见 Poetry lock。无 lock 的路径未发现；子模块未检出，故子模块内部清单未核实 |
| （b）版本钉、校验和、git／URL 直装 | 可疑 | `uv.lock` 的 PyPI 文件带 SHA-256。`openshell-sdk` 钉到 git 修订 `2b9b535669d7348d109ca3193a8114eb30d53435`（`runtime/quantum-agent/Cargo.toml` 第 13 行）。Havoc 镜像在构建时 `git clone --depth=1` 且不钉提交（`containers/c2-havoc.Dockerfile` 第 12 行）。沙箱可选 Ghidra 的 `GHIDRA_SHA256` 默认为空，空则跳过校验（`containers/sandbox.Dockerfile` 第 353、365–366 行）。Sliver 软件包未钉 apt 版本 |
| （c）仿冒或可疑包名、安装钩子、非官方源 | 未发现问题（已查的清单） | 检索到的 `package.json` 无 `postinstall`／`preinstall`。根安装不依赖执行 `setup.py`。`meteorjson` 的 PyPI 主页指向 Trail of Bits 仓库，锁版本 3.13.0 与查询时 PyPI 最新版一致，注释写明它是 orjson 兼容垫片（根 `pyproject.toml` 第 15–16、34–35 行）。未发现非官方 pip／npm 源配置。未对全部间接包名做人工仿冒判定，该长尾为未核实 |
| （d）镜像来源、标签与 digest | 可疑 | 见下方镜像表。项目自己的 GHCR 镜像默认标签是 `${DECEPTICON_VERSION:-latest}`，compose 未写 digest。部分基础镜像有 digest，部分没有。镜像层未拉取 |
| （e）子模块、下载脚本、运行时拉取 | 可疑 | 子模块指针在，工作树未初始化：`benchmark/MHBench` → `3b3db857cb2277da01e121c418966966c2104ee6`；`benchmark/xbow-validation-benchmarks` → `1c15c3289c6496446065adc254dd68104a2e372f`（`.gitmodules`）。`scripts/install.sh` 与 `https://decepticon.red/install` 在查询时刻字节相同，脚本会在解析到发行标签后用发布清单做 SHA-256；`DECEPTICON_SKIP_VERIFY=1` 可跳过（第 294–296 行）。托管脚本与本提交一致只说明该时刻，不说明以后。沙箱构建从 GitHub Releases 拉取 subfinder `v2.17.0`、httpx `v1.12.0`、naabu `v2.6.1` 并用同一发布中的 checksum 文件校验（`containers/sandbox.Dockerfile` 第 13–17、58–64 行）。REA 镜像把 Ghidra 12.1.4 钉了 SHA-256（`containers/rea.Dockerfile` 第 13–20 行）。Sliver 来自 Kali apt，不是单独的官方二进制钉版 |
| （f）CI | 未发现问题（已读工作流的触发与 checkout） | `.github/workflows` 中 `uses:` 均带提交 SHA，未见浮动 `@v*`／`@main`。`pull_request_target` 出现在 `changelog-append.yml` 与 `vouch-check.yml`：前者 checkout 的 `ref` 为 `main`（第 37–39 行），后者不检出 PR head，且 `if` 限定 `github.repository_owner == 'BitterSecurity'`（第 12 行）。未实际跑这些工作流 |
| （g）OSV／GHSA | 已确认（锁版本落在公告范围内的条目） | 查询 `https://api.osv.dev/v1/querybatch`。PyPI：`uv.lock` 中非 `decepticon*` 包，命中 0。npm：两份 lock 去重 314 个，命中 0。Go：`go.mod` require（含 indirect 行）命中 `golang.org/x/sys@v0.43.0`。crates.io：六个 lock 去重 696 个，命中见下表。无 `MAL-` 编号。调用这些有漏洞 API 的路径未核实 |
| （h）主要依赖维护状态 | 未核实（只抽查了少数注册表） | 本仓库提交就在查询当日。PyPI 查询时：`deepagents` 锁 0.7.32、登记最新 0.7.53；`openshell` 锁 0.1.11、登记最新 0.1.12；`bs-autobot` 0.1.1 与锁一致；`decepticon` 登记 2.2.2，源码 `version` 为构建时替换的 `0.0.0`（`packages/decepticon/pyproject.toml` 第 2–6 行）。其余间接依赖的维护者与发布节奏未逐包核实。若干 Rust 公告是「无人维护」而不是可利用缺陷，见下表 |

## 镜像（（d），层未拉取）

| 位置 | 镜像 | digest | 结论 |
| --- | --- | --- | --- |
| `docker-compose.yml` 第 16、196、392、410、548、567、627、667 行 | `ghcr.io/bittersecurity/decepticon-*` | 无，默认 `:latest` | 可疑 |
| `docker-compose.yml` 第 70、728 行 | `postgres:17-alpine` | 无 | 可疑 |
| `docker-compose.yml` 第 118、766 行 | `neo4j:5.26.28-community`、`neo4j:4.4.48-community` | 无；标签写到补丁版 | 未发现问题（标签深度有限；层未核实） |
| `docker-compose.yml` 第 330、349 行 | `quay.io/ai-openshell/gateway:${OPENSHELL_GATEWAY_TAG:-0.1.12}` | 无 | 可疑 |
| `docker-compose.yml` 第 797 行 | `docker.io/specterops/bloodhound` 默认 `sha-1a7b3df18a836051643ea3dcb777d20abdb469de` | 无 digest；标签像提交号 | 未发现问题（相对 `edge` 更固定；层未核实） |
| `containers/sandbox.Dockerfile` 第 30、128 行；`containers/c2-sliver.Dockerfile` 第 7 行 | `kalilinux/kali-rolling@sha256:ab7f9873…` | 有 | 未发现问题（基础层指针固定；其上的 apt 包版本仍随构建时仓库浮动） |
| `containers/rea.Dockerfile` 第 1–4 行；`containers/public-web.Dockerfile` 第 2 行 | node、Temurin、ubuntu、rust 构建阶段 | 有 | 未发现问题（层未核实） |
| `containers/c2-havoc.Dockerfile` 第 4、17 行；`containers/cli.Dockerfile` 第 2、30 行；`containers/langgraph.Dockerfile` 第 1 行；`containers/skillogy.Dockerfile` 第 11 行；`containers/quantum-agent.Dockerfile` 第 3、19 行 | `golang:1.22-bookworm`、`debian:bookworm-slim`、`node:24-slim`、`python:3.13-slim`、`rust:1.100-bookworm` | 无 | 可疑 |
| `containers/litellm.Dockerfile` 第 1 行 | `ghcr.io/berriai/litellm:v1.88.1` | 无 | 可疑 |

`containers/openshell/gateway.docker.toml` 第 48–50 行还把沙箱、supervisor 镜像写成无 digest 的标签，其中沙箱默认是 `:latest`。

## 已知漏洞（（g））

只列出查询返回、且锁版本落在公告影响范围内的条目。未核实这些代码路径是否被本仓库调用。

| 生态 | 包与锁版本 | 公告 | 影响与修复 | 出现位置 | 结论 |
| --- | --- | --- | --- | --- | --- |
| Go | `golang.org/x/sys` v0.43.0 | [GO-2026-5024](https://osv.dev/vulnerability/GO-2026-5024)（别名 CVE-2026-39824） | `windows.NewNTUnicodeString` 长度溢出后截断而非报错。修复版本 0.44.0。修改时间 2026-06-09 18:59:22Z，即 2026-06-10 02:59:22 香港时间 | `clients/launcher/go.mod` 直接依赖 | 已确认版本在范围内。启动器是否调用该 Windows API：未核实 |
| crates.io | `serde_json` 1.0.154 | RUSTSEC-2026-0649、RUSTSEC-2026-0650、RUSTSEC-2026-0659 | 不可信 JSON 的校验跳过、栈溢出、错误信息非 UTF-8。修复 1.0.156／1.0.157 | `runtime/sandbox-scanner`、`runtime/sandbox-web`、`runtime/quantum-agent` 以及测试／基准 lock | 已确认版本在范围内。产品是否把不可信 JSON 送入这些 API：未核实 |
| crates.io | `tokio` 1.52.3 | RUSTSEC-2026-0386 | `AsyncFd::new` 一类构造违反 I/O safety。1.52.0–1.53.3 受影响，1.53.3 之后的 1.54.1 不在这段 | `runtime/sandbox-web/Cargo.lock`。同仓库里 quantum／测试 lock 的 tokio 1.54.1 不在该段 | 已确认 sandbox-web 的锁版本在范围内。调用点未核实 |
| crates.io | `url` 2.5.8 | RUSTSEC-2026-0592 | 嵌套 `blob:` URL 上 `Url::origin()` 栈溢出。修复 2.5.9 | `benchmark/agent-runtime`、`tests/agent_parity/rust`、`tests/llm_http/rust`。`runtime/sandbox-web` 与 `runtime/quantum-agent` 的 lock 是 2.5.9 | 已确认测试／基准 lock 在范围内。产品运行时 lock 已是修复版 |
| crates.io | `libsqlite3-sys` 0.35.0 | RUSTSEC-2026-0459 | 经 C SQLite，公告写 CVE-2026-119375。修复 0.39.0 | `tests/agent_parity/rust/Cargo.lock`。quantum lock 为 0.40.0，不在该范围内 | 已确认仅测试 lock。产品 quantum lock 不是这一版本 |
| crates.io | `chrono` 0.4.45、`chrono-tz` 0.8.6 与 0.10.4、`chrono-tz-build` 0.2.1、`unsafe-libyaml` 0.2.11、`backoff` 0.4.0、`instant` 0.1.13、`paste` 1.0.15、`rustls-pemfile` 2.2.0 | RUSTSEC-2026-0543、0555、0559、RUSTSEC-2024-0449、RUSTSEC-2025-0012、RUSTSEC-2024-0384、0436、RUSTSEC-2025-0134 | 公告摘要是无人维护，不是单独的可利用缺陷描述 | 主要在 `runtime/sandbox-web/Cargo.lock` 与 `runtime/quantum-agent/Cargo.lock` | 已确认锁里有这些包，公告类别是维护状态 |

PyPI 与 npm 的上述查询集没有返回漏洞编号。这不等于未查询的镜像层或未初始化子模块没有漏洞。

## 可疑与已确认

### 已确认

- `golang.org/x/sys` v0.43.0 落在 GO-2026-5024 的影响范围内（修复 0.44.0）。
- 上表中的 `serde_json` 1.0.154、`tokio` 1.52.3、`url` 2.5.8、`libsqlite3-sys` 0.35.0 落在对应 RustSec 的影响范围内。
- 查询集没有返回 `MAL-` 恶意包编号。

### 可疑

- 默认镜像标签 `:latest` 且无 digest（compose 与 OpenShell 默认沙箱镜像）。
- `containers/c2-havoc.Dockerfile` 第 12 行克隆 Havoc 默认分支，不钉提交。
- `containers/sandbox.Dockerfile` 第 191 行与 `containers/c2-sliver.Dockerfile` 第 30 行用未钉版本的 Kali 包安装 Sliver；基础镜像 digest 固定，包版本不固定。
- 可选 Ghidra 层在 `GHIDRA_SHA256` 为空时不校验下载（`containers/sandbox.Dockerfile` 第 365–366 行）。
- 一键安装的信任根是 `https://decepticon.red/install`。查询时刻该 URL 与本提交 `scripts/install.sh` 字节相同；脚本之后才校验发行文件。跳过开关在第 294–296 行。这是信任首次获取，不是已确认被篡改。

### 未核实

- 未拉取的镜像层。
- 未初始化的两个子模块内部依赖。
- 有漏洞锁版本是否被本仓库的调用路径碰到。
- 除抽查的五个 PyPI 项目外，间接依赖的维护状态。
- `go.sum` 中若存在未出现在 `go.mod` require 行的模块。
