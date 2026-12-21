# Golang 开发专家团 (Golang Development Team)

由主理人「Gus」统筹五位 Go 专家，覆盖架构规范、并发安全、错误处理、测试与代码审查的一站式研发协作团队。

## 类型

Team 型（多角色协作团队）

## 功能

- **架构设计**（go-architect Frank）：基于 `golang-patterns` 技能，负责目录分层、包与接口设计、Go 惯用法与版本特性对齐。
- **并发与 Context 安全**（go-concurrency-expert Charlie）：基于 `golang-concurrency` 技能，负责 goroutine 生命周期、并发控制、同步原语选型与竞态防护。
- **错误处理与可观测性**（go-error-observability Wendy）：基于 `golang-error-handling` 技能，负责错误链包装、业务错误码、边界日志与脱敏。
- **测试与质量门禁**（go-test-engineer Will）：基于 `golang-testing` 技能，负责表格驱动单测、httptest Handler 测试与 `-race` 验证。
- **代码审查**（go-code-reviewer Sean）：基于 `go-code-review` 技能，负责静态检查与分级审查，给出合并结论。
- **主理人**（golang-dev-team-lead Gus）：负责团队创建、SOP 调度、消息中转与最终报告汇编。

预设工作流：功能开发全流程、代码审查门禁、疑难排障定位；单一维度问题支持直调对应专家。

## 使用示例

- 帮我用 Go 实现一个带超时控制和并发上限的批量请求服务，并补齐单元测试
- 审查我这段 Go 代码的并发安全、错误处理和性能问题，给出分级修改建议
- 为我的 Go 项目设计符合惯用法的目录结构、错误码体系和日志规范

## 引用技能

- `skills/golang-patterns`
- `skills/golang-concurrency`
- `skills/golang-error-handling`
- `skills/golang-testing`
- `skills/go-code-review`

## 头像

头像已生成在 `avatars/` 目录下。如需替换为自定义头像，要求：
- 格式：PNG（推荐）或 JPG
- 尺寸：512×512 px
- 大小：单张不超过 500KB

## 安装

将专家包目录放到专家目录下：

```
C:\Users\zsh\.workbuddy\plugins\marketplaces\my-experts\plugins\golang-dev/
```

然后运行注册命令使其可见：

```bash
python3 scripts/register_expert.py <expert-dir>
```

## 打包分享

```bash
zip -r golang-dev.zip golang-dev/
```
