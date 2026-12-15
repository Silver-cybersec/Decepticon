# 验收矩阵

审计对象：<https://github.com/Silver-cybersec/Decepticon>（fork；上游 <https://github.com/BitterSecurity/Decepticon>）。
基准提交：[`37498c82d828f00a3c81211ae6f0ae5fa859e984`](https://github.com/Silver-cybersec/Decepticon/commit/37498c82d828f00a3c81211ae6f0ae5fa859e984)。
公开接口查询时刻：2026-12-15 20:19–20:20 香港时间（Asia/Hong_Kong，UTC+8）。
本文件先按本单四项约束列检查项，再按启用模块填证据与结论。未启用模块与未做的动态检查一律标未覆盖，不补写。

## 四项约束

| 需求 | 检查项 | 证据 | 结论 | 未覆盖 |
| --- | --- | --- | --- | --- |
| 范围只覆盖指定 fork、指定提交、与上游 HEAD 的差异记录，以及列出的六个模块 | 本地 `HEAD`、GitHub `get_commit`、`compare`（base 为该 SHA，head 为上游 `main`） | 两侧 SHA 与树 `78c0cd3270285c779a98fd943a180a9a53978939` 相同；compare `status=identical`，`ahead_by=0`，`behind_by=0`，`total_commits=0`。[比较页](https://github.com/BitterSecurity/Decepticon/compare/37498c82d828f00a3c81211ae6f0ae5fa859e984...main) | 查询时刻 fork 基准与上游 `main` HEAD 一致，无内容差异可扩审 | 查询时刻之后的新提交；未启用的拓扑全表、部署方案与加固建议、性能、许可证深挖、私库留存 |
| 执行环境不假定 pstack 或同名技能 | 只按本单书面方法做静态阅读与只读查询 | 无 pstack 输出；报告不写 pstack 已启用 | 未使用 pstack，也未做对抗性运行复核 | 正式 interrogate 或同等动态复核 |
| 只读边界：不安装、不部署、不拉起靶场或 C2、不对真实目标测试 | 阅读源码、渲染级阅读 compose/Dockerfile/lock、只读 OSV／PyPI／安装脚本字节比对 | 未执行 `docker compose up`、安装脚本、攻击工具或编译。`https://decepticon.red/install` 仅做 GET，与 `scripts/install.sh` 字节相同（SHA-256 `3c504628abe544fa4cb7ad16b20dda9511cd7d70637fe1ad28cbbbe4c87908f1`） | 遵守只读边界。安装脚本比对不是执行，也不是可部署验证 | 动态验证、镜像层内容、子模块工作树、LangSmith 追踪页是否仍可打开 |
| 实证与推断分开；每条已确认发现带路径、行号和该提交链接 | `audit/findings.json` 与报告各节 | 见各发现的 `evidence_url` | 已确认与未核实分开写 | 依赖包内部未随仓库检出的默认行为（例如 `langgraph-api` 是否另有隐式鉴权） |

## 启用模块

| 需求 | 检查项 | 证据 | 结论 | 未覆盖 |
| --- | --- | --- | --- | --- |
| 概览与源 | SHA、作者、时间、目录、语言规模、许可证标识、与上游 HEAD | 提交作者 Minseok CHOI（GitHub `PurpleCHOIms`），作者时间 2026-12-15 10:20:17Z，即 2026-12-15 18:20:17 香港时间。GitHub `size` 333833 KB。本机工作区不含 `.git` 约 49MB，`.git` 约 79MB。语言行数见报告第 1 节 | 基准与任务书一致；树与上游 HEAD 一致 | 子模块 `benchmark/MHBench`、`benchmark/xbow-validation-benchmarks` 未检出，规模不含其内容。许可证只核对 SPDX 标识，未做条款深挖 |
| 架构 | 编排分工、模型接入、工具、沙箱、信任边界 | `langgraph.json`、`decepticon/agents/standard/decepticon.py`、`decepticon/llm/factory.py`、`decepticon_core/types/llm.py`、`decepticon/backends/providers.py`、`docker-compose.yml`、`docs/architecture.md`、`docs/agents.md` | 默认执行边界是 OpenShell 准入加上 LiteLLM 代理；常驻 Kali 沙箱与 `langgraph dev` 仍在 compose 中。`docs/architecture.md` 开头仍指向旧提交 `96b70861`，与本基准不一致 | 未画拓扑全表。Rust `runtime/quantum-agent` 只记为可选叠加，未逐函数审计 |
| 代码安全 | 危险执行、默认凭据、硬编码密钥、外传、隔离、暴露、容器逃逸面、C2 鉴权、审批门 | `audit/findings.json`：高 3、中 4、低 1 | 故意红队能力与对部署者的风险已分开。高风险集中在默认 start 的 Docker 套接字与宿主机网关、常驻沙箱执行接口无令牌、Havoc 固定操作员口令 | 未动态证明可利用性。未读 `langgraph-api` 包内是否另有鉴权。未覆盖部署加固专章 |
| 功能与使用 | README 宣称对照代码；入口、命令、配置、工作流 | `README.md`、`benchmark/results/README.md`、`docs/benchmark-comparison.md`、启动器 `clients/launcher/cmd/*.go` | 编排、模型网关、MCP、可选 C2 与技能树在源码中有对应实现。XBOW 分数为项目自评。README「16 个专家」与图注册数量不一致；「Docker 套接字驱动沙箱」与当前默认提供者不一致 | 全部功能未实测。未打开 LangSmith 链接。题目集子模块未检出 |
| 编译与部署要求 | 构建方式、版本、硬件依据、外网依赖、文档与代码不符 | `docs/setup-guide.md` 第 25–32 行、`.python-version`、`pyproject.toml`、`clients/launcher/go.mod`、`runtime/quantum-agent/Cargo.toml`、各 Dockerfile | 要求来自文档与清单。硬件数字只见于安装文档 | 未编译、未安装、未拉取镜像。不得写成已验证可部署 |
| 供应链（a）–（h） | 清单与 lock、钉版本、钩子与仿冒、镜像、子模块与下载、CI、OSV、维护状态 | `audit/supply-chain.md`。OSV `querybatch`：PyPI 锁内包、`go.mod` require、两份 npm lock、六个 `Cargo.lock` | 查询集内无 `MAL-` 记录。已确认若干锁版本落在已知公告影响范围内。浮动标签、未钉的 `git clone`、可选 Ghidra 校验和为空，结论为可疑，不是已确认恶意 | 未拉取镜像层，不能写成层内容安全。未逐包人工审计全部间接依赖的维护者。`go.sum` 未再单独展开超出 `go.mod` 的条目 |

## 本单明确未覆盖

- 拓扑全表
- 部署方案与加固建议（发现中的「建议」只指出应改的默认值，不构成部署方案）
- 性能
- 许可证深挖
- 私库留存（本单为否，未向私库复制）
- 动态验证与可部署性
