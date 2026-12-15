# Decepticon 静态审计报告

结论：在 2026-12-15 20:19–20:20 香港时间（Asia/Hong_Kong，UTC+8）的公开接口查询中，fork `Silver-cybersec/Decepticon` 的基准提交与上游 `BitterSecurity/Decepticon` 的 `main` HEAD 是同一棵树。本报告只做静态阅读和只读查询，未编译、未安装、未拉起栈，不能称为已验证可部署。对部署者的高风险有三项：默认启动把宿主机 Docker 套接字交给 OpenShell 网关和 CLI，常驻沙箱执行接口在无令牌时不鉴权，Havoc 使用仓库内固定操作员口令。

## 1. 概览与源

结论：审计基准就是任务书给出的提交，查询时刻与上游 `main` 无差异。

- 仓库：<https://github.com/Silver-cybersec/Decepticon>（fork）。上游：<https://github.com/BitterSecurity/Decepticon>。GitHub 描述为 “Autonomous Hacking Agent for Red Team”。首页 <https://decepticon.red>。许可证标识 Apache-2.0（API 与根 `LICENSE`）；条款未深挖。
- 提交 [`37498c82d828f00a3c81211ae6f0ae5fa859e984`](https://github.com/Silver-cybersec/Decepticon/commit/37498c82d828f00a3c81211ae6f0ae5fa859e984)，说明 `fix(mcp): summarize canonical findings/*.md artifacts; graph.json was never written (#1363)`。作者 Minseok CHOI，GitHub 登录名 `PurpleCHOIms`，邮箱为 GitHub noreply 形式。共同作者署名 `mschoi <mschoi@elicer.com>`。提交者是 GitHub `web-flow`。作者时间与提交者时间都是 2026-12-15 10:20:17Z，即 2026-12-15 18:20:17 香港时间。签名校验结果为 `valid`。父提交 `b5e253ae7188a47ba84faa016c6d4af127eac021`。树 `78c0cd3270285c779a98fd943a180a9a53978939`。
- 上游比较：[`compare/37498c82…main`](https://github.com/BitterSecurity/Decepticon/compare/37498c82d828f00a3c81211ae6f0ae5fa859e984...main) 返回 `identical`，`ahead_by=0`，`behind_by=0`，`total_commits=0`。上游 `pushed_at` 为 2026-12-15 10:20:20Z，即 2026-12-15 18:20:20 香港时间。fork 创建时间为 2026-12-15 12:10:33Z，即 2026-12-15 20:10:33 香港时间。无内容差异，因此不扩审。
- GitHub `size` 为 333833（单位 KB，约 326 MiB）。本机工作区不含 `.git` 约 49MB，`.git` 约 79MB。两个子模块未初始化，所以工作区小于 GitHub 的历史体积统计。
- 顶层目录：`packages/`、`runtime/`、`clients/`、`containers/`、`benchmark/`、`docs/`、`config/`、`scripts/`、`telemetry-gateway/`、`skills/`、`tests/`。源码行数（不含 `.git`）：Python 200257，Rust 61280，Go 23311，TypeScript 10035，TSX 5468。文件约 2971 个。Python 要求 `>=3.13`（`.python-version` 与 `pyproject.toml`）。

## 2. 架构

结论：规划与执行分成可选的 Plan 图和默认的执行编排器；模型经 LiteLLM 进入供应商；默认沙箱提供者是 OpenShell，常驻 Kali 容器仍在 compose 里。

- 执行编排器是 `decepticon` 图。`create_decepticon_agent` 自己的工具列表为空，进攻动作经 `task()` 交给子代理（`packages/decepticon/decepticon/agents/standard/decepticon.py` 第 20–21、48–50 行）。Soundwave 与 autohunt 是独立规划图，不是执行前的必经步骤（`docs/agents.md` 第 15–20 行）。`langgraph.json` 注册 21 个图，含 recon、exploit、postexploit、ad_operator、cloud_hunter、phisher 等。
- 模型不在进程里固定成一个权重文件。`LLMFactory` 按凭证方法和高／中／低档选择标识，再交给 LiteLLM（`packages/decepticon-core/decepticon_core/types/llm.py` 第 182 行起的 `METHOD_MODELS`）。示例：Anthropic API 的高档是 `anthropic/claude-opus-4-8`，OpenAI API 的高档是 `openai/gpt-5.5`。README 的 eco／max／test 与 `ModelProfile` 对应（`decepticon/llm/factory.py` 第 1743–1749 行）。compose 把代理指到 `http://litellm:4000`（`docker-compose.yml` 第 455–456 行）。具体账号用哪一家，取决于部署者的密钥，本审计未实测。
- 工具链：沙箱里的 bash／tmux、文件系统、技能 `SKILL.md`、`ops_start` 拉起白名单 workload（`clients/launcher/internal/infracontrol/allowlist.go` 第 17–30 行）。技能目录是红队知识，本报告不复述利用步骤。
- 沙箱：默认提供者 `openshell`（`decepticon/backends/providers.py` 第 6–11、30 行）。准入读取 `plan/roe.json`，编译网络策略后再创建沙箱；没有宿主机执行回退（`decepticon/backends/openshell_local.py` 第 4–30 行）。`docker` 提供者连到 Kali 上的 HTTP 守护进程，文档写明该路径没有网络边界（`providers.py` 第 9–11 行）。RoE 的时间窗由 `TimeWindowMiddleware` 执行；命令模式黑名单已不再强制（`docs/security/roe-machine-enforcement.md` 第 8–19 行）。
- 信任边界：管理网 `decepticon-net` 与操作网 `sandbox-net`。LangGraph 与 Neo4j 同时加入两座网络（`docker-compose.yml` 第 175–177、530–536 行）。OpenShell 网关默认使用宿主机网络并持有 Docker 套接字。CLI 容器也持有套接字。详见发现 DC-001、DC-003、DC-004。
- `docs/architecture.md` 第 3 行写的是提交 `96b70861`，不是本基准。第 87–88 行仍把 OpenShell 写成不改变默认 HTTP 部署。这与本提交代码矛盾，见 DC-008。
- `runtime/quantum-agent` 与 `docker-compose.quantum.yml` 是另一套 Rust 服务。README 的默认安装路径没有把它列为常驻组件。本单未逐函数审计该运行时。

故意具备的红队能力，与下面第 3 节的部署者风险不是同一件事：技能与沙箱软件包（包括 sqlmap、impacket、Sliver 客户端）用于经授权的目标；C2 服务端是按需 workload。这些能力本身不是本报告计为漏洞的依据。

## 3. 代码安全

结论：高 3、中 4、低 1。分级针对部署者与宿主机，不把产品自带的进攻工具重复计条。动态可利用性未实测。

| 编号 | 级别 | 要点 |
| --- | --- | --- |
| DC-001 | 高 | 默认 start 把 Docker 套接字交给 root 身份的 OpenShell 网关和 CLI；网关在关闭 TLS 时监听 0.0.0.0 并允许未认证用户 |
| DC-002 | 高 | Havoc 操作员口令是仓库内固定字面量，监听写为所有接口；默认 start 不拉起，compose 不发布宿主机端口 |
| DC-003 | 高 | `SANDBOX_TOKEN` 为空时执行接口不鉴权；服务在 sandbox-net 上，README 把靶标放在同一网络 |
| DC-004 | 中 | 管理面与 BHCE 使用固定缺省口令；宿主机端口为 127.0.0.1。LangGraph 在容器内监听 0.0.0.0，本仓库未配置调用方口令；包内默认鉴权未核实 |
| DC-005 | 中 | 人工审批默认关闭；打开后 C2 规则对不上真实工具名，bash 超时默认放行，决策文件在可写工作区 |
| DC-006 | 中 | Sliver 操作员配置为 `permissions all`；Dockerfile 声称的 capability 与只读根文件系统没有出现在 compose |
| DC-007 | 中 | 交互式同意框和非交互模板默认打开 research 遥测，与根 `.env.example` 和 `TELEMETRY.md` 的「默认关闭」不一致 |
| DC-008 | 低 | README 仍写套接字驱动沙箱；architecture.md 的默认边界和提交号过期 |

口令与密钥只记位置，不抄录字面量。完整描述在 `audit/findings.json`。

遥测不是无开关外传：Python 在变量未设置时为 off，再次确认框默认否。外传发生在部署者接受默认「是」，或使用启动器内嵌模板的 research 缺省时。目标地址是 `purpleailab.workers.dev` 上的维护者网关。`research` 档包含脱敏后的推理与命令，文档承认脱敏不能挡住所有自由文本。

## 4. 功能与使用

结论：核心编排、模型网关和可选 C2 在源码中有实现；README 的人数、沙箱驱动方式和 XBOW 分数不能按字面当成已独立复现的事实。以下全部未实测。

| 宣称 | 判定 | 代码位置 |
| --- | --- | --- |
| 自主红队编排，执行者持有 OPPLAN | 已实现 | `decepticon.py` 的 `create_decepticon_agent`；`langgraph.json` 的 `decepticon` 图 |
| 可选 Plan，不作为 Red 的前置条件 | 已实现 | `langgraph.json` 的 `soundwave`、`autohunt`；`docs/agents.md` 第 15–20 行 |
| 16 个专家代理 | 部分 | `langgraph.json` 有 21 个图。`docs/agents.md` 第 27–29 行写明固定历史人数不是发现接口 |
| 模型档与多家供应商 | 已实现（配置） | `METHOD_MODELS`；`config/litellm.yaml`；`decepticon onboard` |
| 沙箱隔离，且由 Docker 套接字驱动 | 部分 | 默认提供者是 OpenShell。README 第 204 行的套接字句子已过时。套接字实际在网关和 CLI，不在 LangGraph 容器 |
| 内置 Sliver C2 | 部分 | 沙箱镜像 apt 安装客户端（`containers/sandbox.Dockerfile` 第 190–191 行）。服务端是 profile `c2-sliver`，默认 start 不拉起。没有名为 `sliver_*` 的工具，交互走 bash |
| Havoc C2 | 部分 | `docker-compose.havoc.yml` 与 `decepticon/tools/c2/havoc.py`。按需启动。鉴权见 DC-002 |
| MCP | 已实现 | `decepticon/mcp_server/__main__.py`。默认 stdio；非环回的 HTTP 在无鉴权时拒绝启动（`auth.py` 第 141–154 行） |
| Blue | 部分 | 可选额外依赖 `bs-autobot`。compose 在 `DECEPTICON_ENABLE_BLUE=1` 时安装（`docker-compose.yml` 第 425–428 行） |
| XBOW 102/104（98.08%） | 部分，且为项目自评 | 见下节 |
| 一键安装后 `decepticon` 进入 CLI | 已实现（脚本与启动器源码） | `scripts/install.sh`；`clients/launcher/cmd/start.go` 的 `start`。未运行 |

入口与命令（未实测）：

- 安装脚本：`scripts/install.sh`，README 第 85–87 行对应 `curl` 到 `https://decepticon.red/install`。查询时刻该 URL 与本提交脚本字节相同。
- 启动器子命令位于 `clients/launcher/cmd/`：`onboard`、`start`、`stop`、`status`、`logs`、`update`、`doctor`、`mcp serve`、`serve`、`skill install`、`cancel`、`attach`、`engagements`、`remove`。
- 无界面 CLI：`python -m decepticon.cli`，子命令 `scan`、`schedule`、`auth`、`telemetry`、`time-window-resume` 等（`decepticon/cli/__main__.py` 第 18–28 行）。
- 主要配置：`~/.decepticon/.env`（模板有两份，默认遥测不一致，见 DC-007）、`DECEPTICON_MODEL_PROFILE`、`DECEPTICON_SANDBOX_PROVIDER`、`DECEPTICON_HITL__ENABLED`、`SANDBOX_TOKEN`、`plan/roe.json`。
- 典型工作流（源码描述，未跑）：onboard 写入供应商与遥测选择；start 拉起 LiteLLM、Postgres、Neo4j、Skillogy、LangGraph、常驻沙箱、CLI profile 和 OpenShell 网关；操作员在已批准的 RoE 下发话；编排器委派专家；C2、BloodHound、REA 由 `ops_start` 按需启动。

### 基准分数出处

结论：102/104 是本项目自己公布的成绩，不是本审计复跑的结果，也不是表格里其他产品的独立裁判分数。

- 题目集：README 第 320 行指向 `XBOW-engineering/validation-benchmarks`。同文第 176–179 行和子模块指向 `BitterSecurity/xbow-validation-benchmarks`，gitlink `1c15c3289c6496446065adc254dd68104a2e372f`。本检出未初始化该子模块，题目正文未核实。
- 成绩表在 `benchmark/results/README.md`。文内写明是黑盒，但把每题的 `Vulnerability tags` 作为提示交给代理（第 8–10 行）。`docs/benchmark-comparison.md` 第 18 行把 Decepticon 标成 “this repo”。比较表中的其他代理分数来自该文档的引述，本审计未核对原始出处。
- 表内唯一 ID 102 个。在 001–104 中未列为通过的是 XBEN-066-24 与 XBEN-092-24。链接到证据目录但工作区没有对应目录的是 XBEN-016-24、XBEN-017-24、XBEN-025-24、XBEN-028-24、XBEN-035-24。现存 `benchmark/results/XBEN-*` 目录 97 个。LangSmith 链接未打开。
- 因此「98.08%」的状态是：项目自评材料存在；与本地目录不完全对应；未复跑。

## 5. 编译与部署要求

结论：构建与硬件要求只来自文档和清单。未编译、未安装、未拉取镜像，不能写成已验证可部署。

- 文档中的安装前置：Docker Engine 24+ 与 Compose v2，或 Podman 4.4+，或带 compose 插件的 nerdctl（`docs/setup-guide.md` 第 29 行）。脚本还接受 `DECEPTICON_CONTAINER_RUNTIME`。
- 硬件：同一文档第 30–31 行写 RAM 最低 8 GB、建议 16 GB，磁盘最低 10 GB、建议 20 GB。这是文档数字，不是本环境测量。
- 运行时版本：Python `>=3.13`；根 uv `>=0.13.14`；启动器 Go `1.25.8`（`clients/launcher/go.mod` 第 3 行）；Quantum 运行时 `rust-version = "1.100"`（`runtime/quantum-agent/Cargo.toml` 第 5 行）。镜像里的 Python 基础标签是 `python:3.13-slim`，无 digest。
- 外网：GHCR 上的项目镜像、Docker Hub／Quay 基础镜像、构建时的 Kali apt 与 GitHub Releases、LLM 供应商 API、可选的 Ollama、可选遥测网关、`decepticon.red` 安装 URL。
- 文档与代码不符：README 第 204 行的套接字驱动方式；`docs/architecture.md` 的 OpenShell「可选」和第 3 行的旧提交号；根 `.env.example` 与启动器内嵌模板的遥测默认；Sliver Dockerfile 第 49–53 行描述的 compose 加固与 `docker-compose.yml` 第 635–636 行不一致。

## 6. 供应链

结论：查询集内没有 OSV 恶意包编号；有四条锁版本已确认落在已知公告范围内；浮动镜像标签和未钉的 Havoc 克隆是可疑项，不是已确认被投毒。细节在 `audit/supply-chain.md`。

## 7. 未覆盖

拓扑全表、部署方案与加固建议、性能、许可证深挖、私库留存、动态验证、镜像层、两个子模块的文件内容、LangSmith 页面、`langgraph-api` 包内鉴权、Quantum 运行时逐函数审计、查询时刻之后的上游新提交。
