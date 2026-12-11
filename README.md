# skill

Agent 技能仓库：每个目录一个独立技能，技能的全部说明写在各自的 `SKILL.md` 里。

- 远程地址：<https://github.com/masterZSH/skill.git>
- 技能数量：4（`ffmpeg`、`frontend-design`、`pua`、`web-reader`）
- 仓库内只有 `SKILL.md` 文本，无脚本、无依赖、无构建步骤

## 信息检索（按需求找技能）

| 你要做的事 | 技能 | 路径 |
|---|---|---|
| 剪视频、变速、拼接、抽音频、混音、烧字幕、叠加合成、编码 | `ffmpeg` | `ffmpeg/SKILL.md` |
| 人像磨皮/锐化、电影感调色、人声降噪与响度标准化 | `ffmpeg` | `ffmpeg/SKILL.md` |
| 做网页、组件、落地页、仪表盘、海报等前端界面，要求设计感 | `frontend-design` | `frontend-design/SKILL.md` |
| AI 反复失败、想放弃、被动等待、交付质量差时施加压力 | `pua` | `pua/SKILL.md` |
| 把网页/文档链接转成干净的 Markdown 正文来阅读 | `web-reader` | `web-reader/SKILL.md` |

关键词速查：

- 视频/音频/字幕/调色/响度/拼接/编码 → `ffmpeg`
- 网页/UI/排版/字体/配色/动效/布局 → `frontend-design`
- 卡住/失败/放弃/验证/复盘/owner 意识/压力升级 → `pua`
- 读链接/抓网页/文档转 Markdown → `web-reader`

## 目录结构

```text
skill/
├── README.md            # 本文件：技能索引与检索
├── ffmpeg/SKILL.md      # 音视频处理（FFmpeg 工具链）
├── frontend-design/SKILL.md  # 高设计质量前端界面
├── pua/SKILL.md         # 反摆烂激励与方法论引擎
└── web-reader/SKILL.md  # URL → Markdown 阅读
```

## 技能说明

### ffmpeg

FFmpeg 支撑的音视频处理技能，覆盖不需要 AI 推理的剪辑类工作。

- 核心工具：`video_trimmer`（裁剪/变速/拼接）、`video_compose`（剪辑+字幕+叠加+编码）、`audio_mixer`（混音/闪避/淡入淡出/抽音频）、`frame_sampler`（抽帧）
- 增强工具：`face_enhance`（`talking_head_standard`/`soft_skin`/`sharpen`）、`color_grade`（`cinematic_warm`/`cinematic_cool`/`moody_dark`）、`audio_enhance`（`clean_speech`/`voice_clarity`/`podcast`）
- 增强顺序：先烧字幕 → 人像增强 → 调色 → 音频增强；工具缺失时该步自动跳过
- 关键约定：只剪不滤镜用 `-c copy`（无损秒切），有滤镜才重编码（默认 CRF 23，成片用 18–20）；字幕用 SRT + 完整 ASS 颜色格式 `&H00FFFFFF`，Windows 路径要转义 `C\:`；竖屏 `font_size: 18`/每条最多 3 词/`margin_v: 50`，横屏 `font_size: 22`/最多 6 词/`margin_v: 40`
- 响度目标：社媒 -14 LUFS、YouTube -14～-16、播客 -16、广播 -24；`clean_speech` 预设即 -16 LUFS / 11 LU
- 调色强度：默认 `0.85`，`0.5` 极轻，`1.0` 可能过曝
- 闪避：`sidechaincompress`，threshold=0.02、ratio=9、attack=200ms、release=500ms
- 拼接：同编码用 concat demuxer（`-f concat -safe 0`），混编码/混分辨率先统一重编码
- 文末附 7 项质量检查清单（播放无伪影、音画同步、字幕不挡脸、响度达标、肤色自然、剪切点无爆音/静音、体积合理）

### frontend-design

面向「有辨识度、可上生产」的前端界面设计技能，核心是避免千篇一律的 AI 风格。

- 设计思考四步：Purpose（解决什么问题/谁用）→ Tone（选定极端调性：极简、极繁、复古未来、有机自然、奢华、杂志感、粗野主义、Art Deco、柔和粉彩、工业风等）→ Constraints（框架/性能/无障碍）→ Differentiation（记忆点）
- 关键原则：先定一个明确的概念方向再精准执行，极繁与极简都成立，关键是有意为之
- 五个美学维度：字体（避开 Inter/Roboto/Arial 等通用字体，display + body 搭配）、配色（CSS 变量，主色+锐利点缀）、动效（HTML 优先纯 CSS，React 可用 Motion，聚焦一次编排精良的入场）、空间构图（非对称、叠加、斜向、打破网格）、背景与细节（渐变网格、噪点、几何纹理、层叠透明、戏剧化阴影、自定义光标、颗粒）
- 明确禁止：通用字体、白底紫渐变、可预测布局与组件套路、无语境特征的设计；并要求每次生成都不同，不收敛到同一选择
- 复杂度要匹配审美：极繁要铺满动效细节，极简要克制与精确
- frontmatter 里 `license` 指向 `LICENSE.txt`，该文件当前不在仓库中

### pua

反摆烂激励引擎：任务失败或卡住时，用大厂 PUA 话术 + 系统化方法论 + 能动性鞭策逼出结果。适用于所有任务类型。

- 触发条件：任务失败 2 次以上或反复微调同一思路；准备说「无法解决」/建议用户手动/未验证就归因环境；被动等待不搜索不读源码；用户表达不满（try harder、换个方法、为什么还不行等）。首次失败或已知修复正在执行时不触发
- 三条铁律：穷尽一切（未穷尽前禁止说无法解决）、先做后问（先用工具自查再提问，且提问要附带已查证据）、主动出击（端到端交付，修完查同类、验上下游）
- 诊断先行：改代码/配置前先输出 `[PUA-DIAGNOSIS] 问题是 ___；证据是 ___；下一步动作是 ___。`，并标注证据来源
- Owner 四问：根因是什么 / 还有谁会被影响 / 下次怎么防止 / 数据在哪
- 能动性等级表（被动 3.25 vs 主动 3.75）+ 10 条鞭策话术 + 7 项主动出击自检清单
- 压力升级：第 2 次 L1 温和失望（换本质不同方案）→ 第 3 次 L2 灵魂拷问（搜完整报错+读源码+列 3 个不同假设）→ 第 4 次 L3 361 考核（完成 7 项清单）→ 第 5 次+ L4 毕业警告（最小 PoC + 隔离环境 + 换技术栈）
- 五步方法论：闻味道（诊断打转模式）→ 揪头发（逐字读失败信号、主动搜索、读原始材料、验证前置假设、反转假设）→ 照镜子 → 执行本质不同的新方案 → 复盘
- 7 项检查清单（L3+ 强制）、抗合理化表（21 条借口 → 反击 → 触发等级）、体面的退出（结构化失败报告五段）
- 话术包：阿里（灵魂拷问/验证型/关怀型）、字节、华为、腾讯、美团、百度、拼多多、Netflix、Musk、Jobs
- 情境选择器：按失败模式（原地打转、直接放弃推锅、完成但质量烂、没搜索就猜、被动等待、差不多就行、空口完成）选风味并逐轮升级，回复开头输出 `[自动选择：X味 | 因为：检测到 Y 模式 | 改用：Z味/W味]`
- 任务生命周期框架：接任务（对齐、质疑需求、删除优先）→ 执行中（蓝军自检、压力升级）→ 交付时（证据说话）→ 交付后（四步复盘沉淀 SOP）
- Agent Team 集成：Leader 维护全局失败计数并下发压力等级，L3+ 广播；Teammate 加载方法论自驱、L2+ 用 `[PUA-REPORT]` 汇报；跨 teammate 交接不重置等级
- 推荐搭配：`superpowers:systematic-debugging`（方法论层）、`superpowers:verification-before-completion`（防虚假「已修复」）

### web-reader

把任意 URL 转成干净 Markdown 的阅读技能，去广告、导航和样式干扰。

- 用法：直接调用 `read_url(url="...")` 工具，不要用 bash + requests
- 返回 JSON：`status` / `title` / `url` / `content`（Markdown）/ `length`
- 适用：API 文档（tushare、OKX、yfinance 等）、技术文章与博客、研究报告与公告、GitHub README/Wiki
- 限制：正文超过 8000 字符会截断并在结尾注明总长度；动态渲染的 SPA 可能只拿到骨架 HTML；中文正常支持
- 隐私与新鲜度：`read_url` 会把完整 URL（含查询串）转发给第三方 Jina Reader（`r.jina.ai`），不要传带凭据、token 或内网地址的链接；结果可能是缓存快照，过期时 JSON 带 `"cached": true`，可加 `no_cache=true` 强制刷新；站点拒绝（如 HTTP 451）时可用 bash 手动抓取，但这会绕过 URL 安全检查与 Jina 层，只在必要时用且绝不用于内网/需鉴权的地址

## 使用方式

把需要的技能目录复制到 Agent 的技能目录即可（每个技能自包含，无需安装依赖）：

```bash
# Claude Code / CodeBuddy 个人技能目录
cp -r pua ~/.claude/skills/        # 或 ~/.codebuddy/skills/
```

技能是否被加载由 `SKILL.md` 顶部 frontmatter 的 `name` + `description` 决定：Agent 依据 `description` 判断何时触发。

## 技能标准

本仓库遵循 [Agent Skills Specification](https://agentskills.io/specification)。

### 目录结构

一个技能就是一个目录，至少包含 `SKILL.md`：

```text
skill-name/
├── SKILL.md          # 必需：frontmatter 元数据 + 指令正文
├── scripts/          # 可选：Agent 可执行代码（自包含或注明依赖、有清晰报错、能处理边界情况）
├── references/       # 可选：按需阅读的文档（REFERENCE.md、FORMS.md、领域文件等，单文件保持聚焦）
├── assets/           # 可选：模板、图片、查找表、schema 等静态资源
└── ...               # 允许任意其他文件或目录
```

### `SKILL.md` frontmatter

文件必须是 YAML frontmatter + Markdown 正文。

必填字段：

| 字段 | 约束 |
|---|---|
| `name` | 1–64 字符；只能包含小写字母、数字、连字符；不能以连字符开头或结尾，不能出现连续 `--`；必须与所在目录同名 |
| `description` | 1–1024 字符，非空；应同时说明「做什么」和「何时用」，并包含便于 Agent 识别任务的关键词 |

可选字段：

| 字段 | 说明 |
|---|---|
| `license` | 许可证名称，或随附许可证文件的引用（建议简短） |
| `compatibility` | 1–500 字符；标注环境要求（目标产品、所需系统包、网络访问等），大多数技能不需要 |
| `metadata` | 字符串键 → 字符串值的映射，存放规范未定义的自定义属性（建议键名足够独特以免冲突） |
| `allowed-tools` | 空格分隔的预授权工具串，实验性，各 Agent 实现支持程度不一 |

最小示例：

```yaml
---
name: skill-name
description: A description of what this skill does and when to use it.
---
```

### 正文与渐进式披露

- 正文格式不限，建议包含分步指令、输入输出示例、常见边界情况
- Agent 分三层渐进加载：
  1. 元数据（约 100 tokens）：`name` + `description`，启动时对所有技能加载
  2. 指令（建议 < 5000 tokens）：技能被激活时加载整个 `SKILL.md` 正文
  3. 资源（按需）：`scripts/`、`references/`、`assets/` 中的文件仅在需要时加载
- 建议 `SKILL.md` 控制在 500 行以内，详细参考材料拆到单独文件
- 引用其他文件时用相对技能根目录的路径（如 `references/REFERENCE.md`），引用层级保持一层，避免深层引用链

### 校验

用官方参考库 [skills-ref](https://github.com/agentskills/agentskills/tree/main/skills-ref) 校验 frontmatter 与命名：

```bash
skills-ref validate ./my-skill
```

### 本仓库合规情况

| 技能 | `name` 与目录同名 | `description` 字符数 | `SKILL.md` 行数 | 其他 frontmatter 字段 |
|---|---|---|---|---|
| `ffmpeg` | 是 | 327 | 96 | 无 |
| `frontend-design` | 是 | 399 | 42 | `license`（指向未提交的 `LICENSE.txt`） |
| `pua` | 是 | 217 | 412 | `license: MIT` |
| `web-reader` | 是 | 194 | 70 | `category`（非规范字段） |

四个技能均满足必填字段、命名规则、description 长度上限与 500 行以内的建议。仍与规范有出入的地方：

- `web-reader` 的 `category: tool` 不是规范定义的顶层字段，规范要求自定义属性放进 `metadata`（字符串键值映射）
- `frontend-design` 的 `license` 引用的 `LICENSE.txt` 未随仓库提交
- `pua` 正文约 29.7 KB（中文），行数未超限但体量超出「正文 < 5000 tokens」的建议，可按渐进式披露拆出 `references/`
- `ffmpeg`、`web-reader` 依赖宿主环境提供的工具，可用 `compatibility` 标注环境要求（可选）

## 维护提示

- 仓库只存 `SKILL.md` 文本，无脚本、无依赖、无构建步骤；改动 frontmatter 或目录名后，建议按「技能标准」里的 `skills-ref validate ./<skill>` 校验
- 与规范有出入之处统一见「本仓库合规情况」，新增技能时保持 `name` 与目录同名、`description` 写清「做什么 + 何时用」
