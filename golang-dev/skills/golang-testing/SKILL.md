---
name: golang-testing
description: >-
  编写符合 Go 习惯的表格驱动单元测试、HTTP Handler 测试与竞态安全验证。
  当为 Go 函数或接口补充测试、修复 Bug 前编写复现用例、提升边界覆盖率或执行测试门禁时使用。
  不要用于前端 E2E 测试或生产环境压测脚本。
---

# Golang 表格驱动测试与竞态检查

## 1. 输入与前提
- 确认目标包及被测函数的正常路径、边界条件（空值、零值、极端长度、并发冲突）和错误路径。
- 检查项目现有测试风格（是否使用标准库 `testing`、`testify/assert` 或自定义断言）。

## 2. 执行步骤
1. **表格驱动测试（Table-Driven Tests）**：
   - 将测试用例定义在 `[]struct{ ... }` 切片中，使用 `t.Run(tc.name, func(t *testing.T) { ... })` 执行子测试。
   - 每个用例包含清晰的 `name`、输入参数、预期结果及预期错误（如 `wantErr`）。
2. **资源与环境隔离**：
   - 临时文件使用 `t.TempDir()`，环境变量修改使用 `t.Setenv()`，资源释放统一用 `t.Cleanup()`。
   - 测试 HTTP Handler 时，优先使用 `net/http/httptest` 的 `NewRecorder()` 和 `NewRequest()`。
3. **执行门禁**：
   - 运行 `go test -v -race -count=1 ./目标包/...`。
   - 必要时补充 `go test -cover ./...` 检查关键路径覆盖率。

## 3. 硬约束（Never Do）
- 禁止在单元测试中依赖真实外部公网服务、固定本地端口或未经隔离的共享数据库状态。
- 禁止使用 `time.Sleep` 作为异步完成同步手段（应使用 channel、`WaitGroup` 或带超时的轮询）。
- 禁止为了“让测试变绿”而删减断言或跳过失败的边界用例。

## 4. 输出与验收清单
- 新增/修改的测试覆盖正常路径、边界条件与错误返回。
- 所有测试使用表格驱动 + 子测试结构，支持独立运行。
- `go test -race ./...` 与 `go vet ./...` 全部通过。