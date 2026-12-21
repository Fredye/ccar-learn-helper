# Claude Certified Architect 认证 · 学习路线图

> **目标考试**：Claude Certified Architect – Foundations（考试代码 **CCAR-F**，社区常写作 CCA-F）
> **文档生成日期**：2026-12-19 · 对应官方考纲：**Exam Guide v1.1（2026 年 11 月生效）**
> **版本提示**：2026-12-07 的考试改版只涉及 Associate–Foundations、Developer–Foundations 和 Architect–Professional 三场考试；**Architect–Foundations 不在改版名单内**，当前指南依然有效，现在备考不存在"新旧版切换"风险。（⚠️ 这段改版信息来自社区/二手资料，**Exam Guide 本身没有记载**；以 Guide 的 Document Control 为准：v1.0（2026-07）→ v1.1（2026-11）只改了"注册、证件、支持"三类行政内容，**考试内容未变**。）
>
> **本目录已于 2026-12-21 与官方 Exam Guide v1.1 全文逐条核对，差异与修订记录见 [review_report.md](review_report.md)。** 本文件中凡标注「⚠️ 未核实」的条目，官方 Guide 中查不到，请以官方认证页为准。

---

## 一、认证概览

| 项目 | 内容 |
|---|---|
| 认证全称 | Claude Certified Architect – Foundations |
| 考试代码 | CCAR-F（= CCA-F） |
| 定位 | 验证能否用 Claude API、Agent SDK、Claude Code、MCP 构建**生产级**应用，并做出正确的架构权衡决策 |
| 理想考生 | 有 6 个月以上 Claude API / Agent SDK / Claude Code / MCP 实战经验的解决方案架构师（无强制前置要求） |
| 题量 / 时长 | **60 题 / 120 分钟**（约 2 分钟/题，场景型长题干）。~~含约 135 分钟总在场时间~~ ⚠️ 未核实：Guide 只写了 120 分钟答题时间，签到/NDA 等时间以 Pearson 通知为准 |
| 题型 | 单选 + 多选（题干注明 Select TWO/THREE）；**每题都出自一个生产场景** |
| 场景机制 | 官方公布 **6 个场景**，每场考试随机抽 **4 个**——场景提前公开是最大的备考优势 |
| 及格线 | 量表分 **720 / 1000**（100–1000 量表，标准参照制；≠ 答对 72%）。**合格与否只看总量表分**；各领域正确率仅供参考，**不参与及格判定**（Guide §10） |
| 费用 | **$125**（Guide 确认；合作伙伴折扣体现在结账价）。~~2026-06-30 起由 $99 上调~~ ⚠️ 未核实，Guide 无此记载 |
| 考试形式 | Pearson VUE：在线监考（OnVUE）和/或线下考场（以项目政策为准）。⚠️ **语言（英语/日语）Guide 未记载，未核实**——报名时在 Pearson 页面确认可选语言 |
| 有效期 | 12 个月。续证：到期前在 Partner Academy 完成**免费、非监考（non-proctored）**的评估，须先回顾这一年的变化；**若失效则需重新参加完整考试并支付全额费用**；若考试内容大幅变化，Anthropic 也可能要求重新参加完整考试。（⚠️ "open-book"一词 Guide 未使用） |
| 重考规则 | 首败后 14 天、二败后 30 天、三败后 90 天；滚动 12 个月最多 4 次；**每次重考都要再付费**。限制按单个考试计算 |
| 报名资格 | 通过 Anthropic Partner Academy 注册并跳转 Pearson 预约；无强制课程。⚠️ "需 Claude Partner Network 会员/公司邮箱"**Guide 未写**，未核实——报名前在认证页确认是否有此前置条件 |
| 成绩报告 | 通过/失败 + 量表分 + 各领域正确率百分比（仅供诊断） |
| 申诉 | 对结果有异议，须在通知日/考试日起 **14 天内**向 Pearson VUE 提交；评分标准与单题内容不可申诉 |

### 在 Anthropic 认证体系中的位置

> ⚠️ 本小节（含 CCAR-P、其他认证代码与改版信息）来自社区/二手资料，**官方 Exam Guide 未涉及，未核实**，仅作背景参考，不影响备考 CCAR-F。

Anthropic 的角色化认证覆盖四种角色（2026-07 扩展）：

| 认证 | 代码 | 面向 |
|---|---|---|
| Associate – Foundations | CCAO-F | 非开发者，用 Claude 处理业务工作流 |
| Developer – Foundations | CCDV-F | 构建者，偏实现视角 |
| **Architect – Foundations** | **CCAR-F** | **解决方案架构师：生产决策与权衡（本路线图目标）** |
| Architect – Professional | CCAR-P | 企业级设计、治理、评估的高级认证 |

> **关于 CCAR-P（Architect – Professional）**：$175，2026-12-07 起改版为 70 题（60 计分 + 10 不计分），领域权重向"集成（21%）"和"治理（16%）"倾斜，"利益相关者沟通"从 14% 砍到 7%。新指南不再点名 GDPR/HIPAA 等法规，而是考通过架构控制实现合规（数据驻留、零数据保留、PII 脱敏、审计日志、租户隔离）。它**建议**（但不强制）先有 Foundations 基础。如果你最终目标是 CCAR-P，告诉我，我会把路线图改写成企业治理版。

> ⚠️ **报名前提（未核实）**：二手资料称注册需要 Claude Partner Network 会员身份，但官方 Exam Guide §11 的注册流程只写了"Partner Academy 认证页 → Register → 跳转 Pearson"，**没有提这一前置条件**。建议**第 0 周**先在 [Partner Academy 认证页](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) 点 Register 试一遍，确认有没有会员/邮箱限制；如有，再申请 [Partner Network](https://claude.com/partners)。登录问题可联系 certifications-support@anthropic.com。

---

## 二、考试结构：五大领域与权重

| # | 领域 | 权重 | 约题数 |
|---|---|---|---|
| D1 | Agentic Architecture & Orchestration（智能体架构与编排） | **27%** | 16 |
| D3 | Claude Code Configuration & Workflows（Claude Code 配置与工作流） | 20% | 12 |
| D4 | Prompt Engineering & Structured Output（提示工程与结构化输出） | 20% | 12 |
| D2 | Tool Design & MCP Integration（工具设计与 MCP 集成） | 18% | 11 |
| D5 | Context Management & Reliability（上下文管理与可靠性） | 15% | 9 |

**策略含义**：D1 + D2 合计 45%——近一半考"智能体 + 工具设计"，这是投入产出比最高的两块。D3/D4 各 20% 次之，D5 权重最小但概念贯穿所有场景（错误处理、升级、人工审核几乎每个场景都会出现）。

### 明确不考的内容（指南 out of scope，别浪费时间）

按官方 Exam Guide §17 的 Out-of-Scope 清单：fine-tuning/自训模型；API 认证、计费、账号管理；特定编程语言/框架的实现细节；MCP 服务器的部署与托管（基础设施、网络、容器编排）；Claude 内部架构/训练/权重；Constitutional AI、RLHF、安全训练方法；embedding 模型与向量数据库实现；computer use；视觉/图像分析；streaming API / SSE；rate limit、配额、API 价格计算；OAuth、API key 轮换等认证协议细节；特定云厂商配置（AWS/GCP/Azure）；性能基准与模型对比；prompt caching 实现细节（只需知道它存在）；token 计数算法与分词细节。

---

## 三、学习路线图

### ⭐ 你的专属计划（2026-12-19 定制：Claude 基础较弱 · 每周 ≤5 小时 · 目标 1–2 个月内考试）

> 定制依据：你主要用过 Claude 聊天/网页版，每周可投入 ≤5 小时，目标 1–2 个月内考试。
> 官方考纲假定考生有 6 个月以上实战经验，所以你的计划多了一个**基础补课阶段**，并把总长定为 10 周（约 50 小时）。如果学得好，中段可加速切回下面的标准 8 周节奏。

**建议考位**：现在就去报名，约 **9–10 周后（2027 年 2 月下旬）** 的考位。先占位不亏：OnVUE 开考前 1 小时都能改期，学得快就提前，学不动就顺延。

**教材使用**：第 3–7 周以 `study/` 下对应分册为主教材（每册 = 逐条考点详解 + 「📌 官方补充」+ 示意代码 + 陷阱对照 + 必背清单 + 10 道自测题），`01-核心考点详解.md` 用作考前快速复习摘要；`03-练习题库.md` 的 24 题与各分册自测题（共 50 题）合计 74 道练习，学完对应章节即做。**官方 Exam Guide §9 的 12 道样题是最接近真题难度的材料，建议第 8 周前做一遍并逐题对照解析**（本目录的自编题难度略低于它们）。

| 周 | 主题（每周 ~5 小时） | 产出 |
|---|---|---|
| 1 | **基础补课① Claude Code 上手**：安装、在真实项目里跑 `/init` 生成 CLAUDE.md、试 plan mode、建一个自定义命令；看官方免费课 *Claude Code in Action* | 用 Claude Code 完成一个真实小任务 |
| 2 | **基础补课② Claude API 上手**：第一次 API 调用、tool use 与结构化输出演示；看官方免费课 *Building with the Claude API* | 跑通一个"tool use 强制结构化输出"的脚本（API 费用极低，几美元足够） |
| 3 | **D4 提示工程与结构化输出**（20%）：读 01 文档 D4 章 + 做对应练习 | 8–10 道 D4 题 ≥80% |
| 4 | **D1 智能体架构与编排**（27%，最大权重）：读 01 文档 D1 章；搞懂 agentic loop、`stop_reason`、hooks | 能口述 agent loop 全流程 + hook 拦截原理 |
| 5 | **D2 工具设计与 MCP 集成**（18%）：读 01 文档 D2 章；重点吃透结构化错误（`isError`）与工具描述设计 | 8–10 道 D2 题 ≥80% |
| 6 | **D3 Claude Code 配置与工作流**（20%）：读 01 文档 D3 章——你第 1 周动过手，这周会很快 | CLAUDE.md 层级/规则作用域/CI 集成全部过关 |
| 7 | **D5 上下文管理与可靠性**（15%）+ 场景深挖①（场景 1–3） | 完成升级规则表练习 |
| 8 | **场景深挖②**（场景 4–6）+ 官方考纲第 8 节练习 + 官方 §9 样题 12 道 + 03 题库 24 题首测 | 错题记入 progress.md 错题本 |
| 9 | **限时模考 #1**（60 题/120 分钟，我出题计时）+ 逐题复盘 | ≥700 分，定位最弱领域 |
| 10 | **补最弱领域 + 限时模考 #2 + 考前清单 → 赴考** | 连续两套 ≥750（无领域 <60% 为自设标准，非官方条件） |

**如果必须 8 周内考完**（不推荐）：把第 1–2 周补课压缩进第 3–4 周（每周 2.5h 补课 + 2.5h 领域学习），第 5–6 周的动手练习降级为"读文档 + 概念讲解"。风险：场景题考的是动手直觉，纯阅读很难识别"虚构功能/参数"这类陷阱选项。

**语言提示（未核实）**：二手资料称考试提供英语和日语两种，但官方 Guide 没有语言条目。报名时在 Pearson 页面确认可选语言；若有日语卷且你更熟日语，建议选日语卷。

**本周三件事（合计 ≤5 小时）**：

1. ☐ 在 Partner Academy 认证页点 Register，确认注册前置条件、可选语言、考位（约 30 分钟）→ [认证页](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)
2. ☐ 下载官方考纲 PDF，读第 1–2 节 + 样题（约 1 小时）→ [考纲 PDF](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf)
3. ☐ 安装 Claude Code 并完成第一个任务（2–3 小时）→ 对我说「教我装 Claude Code」，我一步步带你

### 标准 8 周计划（每周 6–8 小时；若你的进度超预期，可切换到此节奏）

### 第 0 周 · 启动（1–2 小时，本周内完成）

- [ ] 在 Partner Academy 点 Register，确认注册前置条件（是否需要 Partner Network 会员——Guide 未写）
- [ ] 下载官方考纲 PDF（42 页，链接见下方资源区），通读第 1–2 节和样题
- [ ] 在 [Partner Academy](https://anthropic-partners.skilljar.com/page/partner-certifications) 注册考试（可先约 4–6 周后的考位，留足学习期；OnVUE 开考前 1 小时可改期/取消，线下考场需提前 48 小时）
- [ ] 自测诊断：告诉我你的背景（用过哪些：Claude Code / API / Agent SDK / MCP），我帮你评估起点和计划调整

### 第 1 周 · 全局打底 + D4 提示工程与结构化输出（20%）

**为什么先学 D4**：它是其他所有领域的基础——结构化输出是智能体可靠性的根基，场景 5/6 直接以它为核心。

- 学习 [01-核心考点详解.md](01-核心考点详解.md) 的 D4 部分
- 官方免费课（[Claude Academy](https://academy.claude.com/) / Partner Academy 备考课）：*Building with the Claude API*
- 动手：写一个带 JSON Schema 的抽取提示，用 tool use 强制结构化输出；设计"缺失字段 → nullable + 理由"的规则

### 第 2 周 · D1 智能体架构与编排（27%，最大权重）

- 学习 D4 之外最重的 D1：agentic loop、`stop_reason`（`tool_use` vs `end_turn`）、coordinator/subagent 模式、Task 工具派生子智能体、hooks 拦截、会话状态/恢复/fork
- **核心心态**：提示词是概率性的，**必须永远成立的规则要用代码保证**（hooks、窄工具、校验层）——这是贯穿全卷的命题
- 动手：用 Agent SDK 写一个完整 agentic loop（正确终止于 `end_turn`）；给循环加 max-iterations 保险丝

### 第 3 周 · D2 工具设计与 MCP 集成（18%）

- 工具描述即提示词（何时用/不用/输入含义）；MCP `isError` 结构化错误；工具在智能体间的分布（每个智能体拿少而精的工具）；`.mcp.json` 与环境变量展开；内置工具（Read/Write/Edit/Bash/Grep/Glob）选型
- 动手：写一个返回结构化错误的 MCP 工具（失败时说明缺什么、调用方下一步该做什么）；配置一个 `.mcp.json` 用环境变量注入密钥

### 第 4 周 · D3 Claude Code 配置与工作流（20%）

- CLAUDE.md 层级（user / project / 子目录）；`.claude/rules/` + YAML frontmatter 路径作用域；`.claude/commands/` 与 `.claude/skills/`（SKILL.md frontmatter：`context: fork`、`allowed-tools`、`argument-hint`）；plan mode vs 直接执行；CI 集成（`-p/--print`、`--output-format json`、`--json-schema`）
- 动手：给你自己的一个真实项目配置 CLAUDE.md 层级 + 一条路径作用域规则 + 一个自定义命令

### 第 5 周 · D5 上下文管理与可靠性（15%）

- 长会话事实丢失与"中间丢失"效应；scratchpad 文件与结构化状态摘要；升级触发器（**基于规则，不基于情绪/自信度**）；多智能体错误传播（失败不得伪装成空成功）；人工审核工作流与置信度校准；信息溯源
- 动手：给第 2 周的 agent loop 加"失败显式上报 + 升级摘要"机制

### 第 6 周 · 六大场景深挖 + 考纲练习

- 逐场景推演（见 [02-场景与答题技巧.md](02-场景与答题技巧.md)）：每个场景预判"会考什么、陷阱是什么"
- 完成官方考纲第 8 节的准备练习（build 类练习）
- 用 [03-练习题库.md](03-练习题库.md) 做第一轮自测，记录错题模式

### 第 7 周 · 限时模考 ×2

- 完整模拟：60 题 / 120 分钟（可以让我分批出题计时）
- 每套之后逐题复盘——**包括做对的题**（确认是会的还是蒙的）
- 统计 13 种错误答案模式各命中几次，找出你的系统性弱点

### 第 8 周 · 补漏 + 收官

- 针对最弱的 2 个领域重做专项（回读 01 文档对应章节 + 再测一轮）
- 最后一套模考；模考稳定 ≥ 750 且各领域 ≥ 60% 即可安心赴考
- 考前 48 小时：只看 cheat sheet 级材料（02 文档的模式表 + 01 文档的陷阱清单），不做新题

### 压缩版：4 周速成（每周 10–15 小时，适合有实战经验者）

| 周 | 重点 |
|---|---|
| 1 | 通读官方考纲两遍（含样题）+ 三门官方免费课 + D1/D4 核心概念 |
| 2 | 动手做考纲第 8 节全部练习：agent loop、MCP 工具、Claude Code 项目配置、校验-重试抽取管线 |
| 3 | 限时模考（60 题/120 分钟）×2 + 逐题复盘 + 错题模式归类 |
| 4 | 补最弱两个领域 + 最后一套模考 + 休息 |

---

## 四、里程碑与自测标准

| 检查点 | 达标线 |
|---|---|
| 每个领域学完 | 该领域分册自测（10 题）+ 03 题库对应题，正确率 ≥ 80% |
| 第 6 周末 | 13 种错误答案模式（⚠️ 社区整理，非官方；见 02 文档）能在 10 秒内识别并套用到题目上；官方 Exam Guide §9 的 12 道样题至少做过一遍并读完解析 |
| 第 7 周末 | 连续两套模考 ≥ 750 量表分。"无单一领域 < 60%"是**自设的稳健性标准**，不是官方合格条件（官方只看总量表分，各领域百分比仅供诊断） |
| 考前 | 能用"五步法"（见 02 文档）在 2 分钟内处理任何一道题 |

---

## 五、资源清单

### 官方（权威，以它们为准）

- [CCAR-F 官方认证页（报名/考纲/FAQ）](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)
- [官方考纲 PDF v1.1（42 页，含场景、30 条任务陈述、练习、技术附录、样题）](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf)
- [Architect–Foundations 免费备考课](https://anthropic-partners.skilljar.com/page/claude-certified-architect-foundations-prep-courses)
- [Partner Academy 认证总页](https://anthropic-partners.skilljar.com/page/partner-certifications) · [认证 FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications) · [考试政策](https://anthropic-partners.skilljar.com/page/policies-certifications)
- [Pearson VUE – Anthropic 考试页](https://www.pearsonvue.com/us/en/anthropic.html)（约考与考试日要求）
- [Claude Academy](https://academy.claude.com/)（免费课：*Building with the Claude API*、*Introduction to Model Context Protocol*、*Claude Code in Action*）
- 技术文档：[Platform Docs](https://platform.claude.com/docs/en/home) · [Claude Code Docs](https://code.claude.com/docs/en/overview) · [Cookbooks](https://platform.claude.com/cookbook/)

### 社区（非官方，辅助参考）

- [Amey-Thakur/CLAUDE-CERTIFICATIONS](https://github.com/Amey-Thakur/CLAUDE-CERTIFICATIONS)：CCAR-F 学习页、50 道练习题、3 套模拟卷、在线 60 题考试模拟器、作弊单（cheat sheet）
- [ilouhmam2/ccar-f-claude-certified-architect-study-guide](https://github.com/ilouhmam2/ccar-f-claude-certified-architect-study-guide)：五领域/六场景/30 任务陈述/13 种错误答案模式总结 + 免费 Pocket Guide
- [raywang.ai 考试指南](https://raywang.ai/en/tutorials/claude-exams/exam-changes-december-7-2026)：改版对照（主要覆盖 CCAR-P 等改版考试）

---

## 六、这个文件夹怎么用

| 文件 | 用途 |
|---|---|
| `README.md`（本文件） | 总路线图：考什么、怎么学、学到什么程度算够 |
| `01-核心考点详解.md` | 五大领域考点**快速复习摘要**（考前回顾用；日常学习以分册为主） |
| `02-场景与答题技巧.md` | 六大场景推演 + 13 种错误答案模式（社区整理，非官方）+ 五步法 + 考场策略 |
| `03-练习题库.md` | 24 道原创练习题（含答案解析与 task statement 标注），难度向官方样题靠拢 |
| `progress.md` | 学习进度追踪 + 模考记录 + 错题本模板 |
| `review_report.md` | 与官方 Exam Guide v1.1 的对照审查报告 + 修订记录 |
| `study/D1–D5-*.md` | **五大领域分册详解（第 3–7 周主教材）**：逐条任务陈述展开 + 「📌 官方补充」+ 示意代码/配置 + 考点陷阱 + 必背清单 + 每册 10 道自测题（含答案解析） |

## 七、我能怎么辅助你学习

随时对我说：

- **「开始第 N 周」** → 我带你过该周内容，布置练习并检查
- **「考我 D1/D2/D3/D4/D5」** → 我按该领域权重出场景题（含多选），逐题判分、讲解、记入错题本
- **「来一套模拟考」** → 我分批出 60 题限时模拟，最后按领域出分报告
- **「讲讲 ×××」** → 概念讲解（如 stop_reason、PreToolUse hook、CLAUDE.md 层级、isError……）
- **「帮我做动手练习」** → 我陪你搭 agent loop、MCP 服务器、Claude Code 配置等 lab
- **「设置每日学习提醒」** → 可以给你建定时任务，每天推送当日学习内容与测验（需要你明确说要）

---

## 八、考前 48 小时清单

- [ ] **证件**：携带有效、未过期的政府颁发带照片证件，**证件姓名须与注册姓名完全一致**（Guide §12）。姓名只能自行修改一次，确认档案后锁定；线下考场的修改每天同步一次，至少提前 24 小时改，OnVUE 近实时同步。有疑问发邮件 certifications-support@anthropic.com
- [ ] **无障碍/特殊安排**：必须由 Pearson VUE **批准后**才能预约，批准前不要订考位
- [ ] 知晓考前会弹出**保密协议（NDA）**，不接受则考试终止且不退款；考试内容不得外传
- [ ] 确认改期/取消截止：OnVUE 开考前 1 小时、考场开考前 48 小时，之后改期会没收考费；迟到/缺考同样没收并需重新报名
- [ ] 确认考试形式（OnVUE 在线监考需安静房间、有效证件、桌面清理，全程在摄像头视野内；线下考场提前查路线）。手机、智能手表/眼镜、耳机、学习资料均禁止
- [ ] 重读 02 文档的"13 种错误答案模式"和"五步法"
- [ ] 重读 01 文档各领域"常见陷阱"小节
- [ ] 检查网络/设备（OnVUE）或证件/路线（考场）
- [ ] 考场策略演练：60 题 / 120 分钟，第一遍每题约 1.5 分钟（≈90 分钟），标记难题跳过，留 25–30 分钟复查
- [ ] 考后：成绩报告含总量表分与各领域百分比；**认证有效期 12 个月**，到期前完成免费续证评估，失效则需重考并付全额费用
- [ ] 早睡。模考已达标的话，信心比新题重要