---
name: golang-concurrency
description: >-
  指导 Go 并发编程中的 goroutine 生命周期管理、Context 传递、锁/原子操作选型与竞态防护。
  当编写并发任务、异步队列、后台 Worker、使用 channel/errgroup/sync 包或排查数据竞争与内存泄漏时使用。
  不要用于纯同步 CRUD 接口开发或静态配置修改。
---

# Golang 并发与 Context 安全规范

## 1. 输入与前提
- 明确并发任务的退出触发条件（超时、父请求取消、进程优雅停机）与最大并发上限。
- 检查调用链是否已经传递 `context.Context`。

## 2. 执行步骤
1. **Context 规范传递**：
   - `context.Context` 必须作为函数的第一个参数，命名为 `ctx`。
   - 派生出带超时或取消的 `ctx`（`WithTimeout` / `WithDeadline` / `WithCancel`）时，必须紧跟 `defer cancel()`。
2. **生命周期与并发控制**：
   - 每个启动的 goroutine 必须有明确的退出路径（监听 `ctx.Done()` 或输入 channel 关闭），确保不会泄漏。
   - 批量并发请求优先使用 `golang.org/x/sync/errgroup` 的 `WithContext` 与 `SetLimit(n)` 控制并发度与错误收敛。
   - 热点并发回源场景优先评估 `singleflight.Group` 防止缓存击穿。
3. **同步原语选型**：
   - 简单计数器/标志位用 `sync/atomic`；保护复合状态用 `sync.Mutex` / `sync.RWMutex`；避免在持有锁期间执行网络/磁盘 I/O。
4. **竞态验证**：执行 `go test -race ./...` 确认不存在数据竞争。

## 3. 硬约束（Never Do）
- 禁止将 `context.Context` 存储在结构体字段中（应按调用参数传递）。
- 禁止在 HTTP Handler 或业务请求中启动“即发即忘（fire-and-forget）”且无退出/超时机制的 goroutine。
- 禁止无界启动 goroutine 处理外部输入切片（必须有 worker pool 或并发上限）。
- 禁止复制已使用的 `sync.Mutex`、`sync.WaitGroup` 等同步原语。

## 4. 输出与验收清单
- 所有 goroutine 均可被 `ctx` 取消或通道关闭优雅回收。
- 并发度受控，不存在无界创建 goroutine 的路径。
- `go test -race ./...` 运行通过，无数据竞争告警。