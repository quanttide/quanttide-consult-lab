# AGENTS

quanttide-consult-lab 仓的 AI 代理工作约定。

## 仓库是什么

本仓是量潮咨询管理实验室，两个并列成员：

- `src/provider` —— 解决方案清单的数据面服务（Go）：接口提交方案，持久化走 file/oss 两个驱动。
- `src/lite` —— 解决方案清单静态站（Vite + React）：读自己的数据文件出页面。

## 纪律

- 原型优先：先让一条链路端到端跑通，再考虑规范与抽象。
- 定型即搬走：验证过的实现搬进本领域应用仓或标准库，本仓不留副本。
- 实验数据不进生产桶，环境变量前缀 `CONSULT_LAB_`。

## 关键文件

| 文件 | 用途 |
|---|---|
| [README.md](README.md) | 两件成员的总览与 provider 命令 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 数据纪律、运行命令、代码规范、发布流程——**提交前必读** |
| [CHANGELOG.md](CHANGELOG.md) | 仓级变更记录 |
| `src/provider/README.md` | provider 路由表、环境变量表、验证命令 |
| `src/provider/CHANGELOG.md` | provider 版本条目（`provider/v*`） |
| `src/provider/docs/` | 用户指南、API 参考、开发指南 |

## 工作纪律

- 改 provider 代码后跑 `go build ./...`、`go vet ./...`、`go test ./...`，三条全绿才收工。
- 发版：版本号改 `src/provider/internal/version`，CHANGELOG 加 `provider/v*` 一节，打 `provider/v*` 标签；三处一致。
- 密钥只经环境变量注入（`QTCLOUD_OSS_*`），不写进代码、不进镜像层、不进文档。

## 提交纪律

- Conventional Commits，中文描述（如 `docs(provider): 补齐容器化与文档`）。
- CHANGELOG 随发版同步：发版那一次提交里，`src/provider/CHANGELOG.md` 的条目与 tag 同步落地。
- 不动 `src/lite` 与它未推送的提交；不 push、不打 tag、不改版本号，除非用户明示。
