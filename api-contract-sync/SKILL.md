---
name: api-contract-sync
description: >-
  以单一事实源同步 MySQL DDL、Go GORM 模型、Gin 请求响应结构体、proto3 定义与扁平化 JSON Schema（无 $ref）。
  当新增/修改接口字段、把 DDL 转为 Go struct、同步 proto 或生成 Apifox/Swagger 导入用 JSON Schema 时使用。
  不要用于纯前端样式调整、无契约变更的内部算法优化或通用 SQL 性能调优。
---

# API 契约同步（DDL ↔ GORM ↔ Gin ↔ proto3 ↔ JSON Schema）

## 1. 输入与前提
- 开始前必须明确本次变更的 **单一事实源（Single Source of Truth）**（例如以 MySQL DDL、Go struct 还是 `.proto` 为准）。
- 确认需要同步的目标产物集合，若用户未说明，先简要确认再动手修改。

## 2. 执行步骤
1. **解析事实源**：提取字段名、数据类型、是否可空/必填、默认值、枚举值、长度限制与字段注释。
2. **字段映射与对齐**：
   - **MySQL DDL ↔ GORM Model**：精确映射 `gorm:"column:...;type:...;not null;default:...;comment:..."` 及索引/唯一键。
   - **Gin 请求/响应 Struct**：配置 `json` tag（统一命名风格，如 `snake_case`）与 `binding` 校验标签（`required`、`max`、`oneof` 等）；注意不向响应暴露敏感字段。
   - **proto3 定义**：对齐消息字段名与类型（注意 `int64` / `uint64` / `google.protobuf.Timestamp` 约定），**不得随意复用或修改已有字段编号**。
   - **扁平化 JSON Schema**：展开所有嵌套对象与数组元素，生成自包含、可直接导入 Apifox/Swagger 的 JSON Schema，包含 `type`、`description`、`required` 与约束字段。
3. **一致性校验**：
   - 核对所有产物中的字段名、必填性、枚举与类型是否 100% 对应。
   - 若生成了 Go 代码或 proto，运行 `go build ./...` 或 `protoc`（如环境可用）验证语法正确。

## 3. 硬约束（Never Do）
- 禁止在生成的 JSON Schema 中使用 `$ref` 或 `$defs`（必须完全扁平化展开）。
- 禁止擅自修改既有 `proto3` 字段的 tag 编号，新增字段必须使用未占用编号。
- 禁止将密码哈希、内部秘钥等敏感数据库字段同步暴露到对外响应 Struct 或 JSON Schema 中。
- 禁止在未确认的情况下臆造缺失的业务字段、枚举值或默认值。

## 4. 输出与验收清单
- 已明确声明单一事实源及本次同步的文件列表。
- 所有产物字段名称、类型、必填项与注释完全一致。
- JSON Schema 为合法 JSON 且完全不含 `$ref`。
- Go 代码可通过编译检查，敏感字段已隔离。