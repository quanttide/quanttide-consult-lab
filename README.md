# quanttide-consult-lab

量潮咨询管理实验室 — 咨询方案清单的原型与实验场，结构与本领域应用一致（`src/` 下 lite 与 provider 两个 scope），允许先跑通再规范。当前提供两件：

- **lite**（`src/lite`）——解决方案清单静态站（Vite + React）：在研发中的咨询方案按方向、方案、步骤三层上架。
- **provider**（`src/provider`）——清单的数据面服务（Go）：lite 背后的接口，让方案提交不必改前端数据文件再发版。模块 `github.com/quanttide/quanttide-consult-lab/src/provider`，二进制 `quanttide-consult-lab-provider`，环境变量前缀 `CONSULT_LAB_`（OSS 凭证沿用组织统一的 `QTCLOUD_OSS_`）。

## 边界

- 原型先跑通再规范：实验代码不追版本与发布纪律，跑通就够。
- 定型后搬进本领域应用仓或标准库，本仓不留第二份。
- 数据是实验数据，不对生产桶写入。

## 目录

- `src/lite` — 解决方案清单静态站（Vite + React）
- `src/provider` — 解决方案清单数据面服务（Go，见其 [README](src/provider/README.md)）

## provider 命令

```bash
cd src/provider
go build ./... && go vet ./... && go test ./...   # 本地检查三条
go run ./cmd/server                                # 起服务（file 驱动）

# 发版：版本号改 internal/version，CHANGELOG 加 provider/v* 一节，
# 打 provider/v<版本> tag（如 provider/v0.1.0-alpha.1）
```

## 许可

[Apache 2.0](LICENSE)
