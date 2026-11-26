# Superpowers 技能工作流与 Subagent 驱动开发：核心设计摘要

> **来源**：`tmp/superpowers`（obra/superpowers，plugin version 7.0.2，MIT）
> **整理日期**：2026-11-26
> **用途**：提炼该项目让 agent 稳定执行长任务的设计要点，供本仓库的 agent 实践参考。

---

## 目录

- [1. 总体定位](#1-总体定位)
- [2. 技能工作流骨架](#2-技能工作流骨架)
- [3. 计划层的四个防漂移区块](#3-计划层的四个防漂移区块)
- [4. Subagent 驱动开发（SDD）](#4-subagent-驱动开发sdd)
- [5. 为什么这套设计能正确运行](#5-为什么这套设计能正确运行)
- [6. 元层：技能如何被开发](#6-元层技能如何被开发)
- [7. 可借鉴要点](#7-可借鉴要点)

---

## 1. 总体定位

Superpowers 不是提示词模板集合。它是一套**用 TDD 方法开发的、带强制触发机制的软件工程方法论**。

三条核心设计思想：

1. **技能是代码，不是文档。** 技能塑造 agent 行为，所以技能本身要经过 RED-GREEN-REFACTOR 测试。
2. **流程是强制的，不是建议。** 入口技能要求“有 1% 可能适用就必须调用”。
3. **证据高于声明。** 没有当场运行的验证输出，就不许说“完成”。

---

## 2. 技能工作流骨架

```
SessionStart 注入 using-superpowers（引导）
        │
        ▼
brainstorming ──► using-git-worktrees ──► writing-plans
（问出真实意图）      （隔离工作区）           （可执行的计划）
        │
        ▼
subagent-driven-development  或  executing-plans
（每任务一个新实现者 + 每任务审查） （本会话内联执行 + 末尾一次审查）
        │
        ├── test-driven-development（贯穿每个任务）
        ├── systematic-debugging（出错时）
        ├── requesting-code-review（任务间 / 分支末）
        ├── verification-before-completion（声明前）
        ▼
finishing-a-development-branch（合并 / PR / 保留）
```

### 2.1 各阶段的关键约束

| 阶段 | 核心产物 | 关键设计 |
|---|---|---|
| brainstorming | `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` | 先“看”再“问”；先让对方描述“为什么”再给选项；200-300 字回放确认；**HARD-GATE：设计稿未批准，不得写任何产品代码**；项目级设计先派 builder 子 agent 预读，把问题分成“已答 / 小事 / 必须问”三堆 |
| using-git-worktrees | 隔离 worktree | 先检测是否已在隔离区（含 submodule 排除）；优先用宿主原生工具，其次 `git worktree`；删除前验证目录已被忽略 |
| writing-plans | `docs/superpowers/plans/YYYY-MM-DD-<feature>.md` | 写给“没看过这份代码的人”；每个任务含 Files / Interfaces（Consumes、Produces）/ 逐步骤；步骤 = 一个可检查的动作；计划只写实现者无法自己决定的事 |
| SDD / executing-plans | `.superpowers/sdd/<plan>/` 下的 brief、report、review diff、`progress.md` 账本 | 见第 4 节 |
| finishing-a-development-branch | 分支收尾 | 先跑全量测试；测试不过不给菜单；detached HEAD 只给 2 个选项 |

### 2.2 计划的粒度规则

- **任务**：能独立携带测试周期、值得一个独立审查门的最小单元。
- **合并**：把 setup、配置、脚手架、文档折进需要它们的交付物任务。
- **拆分**：只有当审查者可能批准一个任务而拒绝其邻居时，才拆。
- **步骤**：一个动作，一个可检查结果。典型序列是“写失败测试 → 跑并看它失败 → 写最小实现 → 跑并看它通过 → 提交”。

---

## 3. 计划层的四个防漂移区块

每份计划文档固定包含：

1. **Global Constraints** — 从 spec 原样抄来的精确值（版本下限、依赖限制、命名与文案规则、平台要求）。每个任务隐含继承。
2. **Interfaces** — 本任务消费 / 产出的精确签名。实现者只看自己的任务，靠这里知道邻居的命名与类型。
3. **Review Focus** — spec 隐含但任务测试未覆盖的 5 类输入 / 失败模式，逐条绑定到拥有该代码的任务测试里。
4. **Spec 路径** — 计划是 spec 的论证，spec 是约束权威。执行者读两者。

**Self-Review 五检**：

- spec 覆盖（每条需求都能指到一个任务）
- 步骤扫描（每步只允许一个合理实现）
- 类型一致（Task 3 的 `clearLayers()` 不能在 Task 7 变成 `clearFullLayers()`）
- Review Focus 是否都有测试
- 篇幅比例（计划比 spec 长数倍 = 已在转录代码）

> 核心 motto：计划是实现者无法独自做出的决策集合。计划比它描述的代码还长，就是写错了。

---

## 4. Subagent 驱动开发（SDD）

### 4.1 一轮任务的闭环

```
记录 BASE (git rev-parse HEAD)
   → task-brief 脚本抽取任务全文到文件
   → 派实现者子 agent（模型显式指定）
   → 实现者问问题 / 实现 / TDD / 提交 / 自审 / 写报告文件
   → 只回 4 类状态 + 提交 + 一行测试摘要（<15 行）
   → review-package 脚本生成 diff 包（BASE..HEAD）
   → 派任务审查者（spec 合规 + 代码质量，双裁决）
   → 有问题进 fix-loop（最多 5 轮）
   → 账本写 "Task N: complete (...)"
```

实现者返回的 4 类状态：`DONE`、`DONE_WITH_CONCERNS`、`BLOCKED`、`NEEDS_CONTEXT`。后三类各有固定处置路径，不得无视升级。

### 4.2 关键机制与它防止的失败

| # | 设计 | 防止的失败 |
|---|---|---|
| 1 | **新子 agent / 任务，绝不继承会话历史** | 上下文污染、注意力稀释 |
| 2 | **文件交接，不粘贴内容**：brief、report、review package 都是文件 | 一次会话曾把 42k 字符派发提示里 99% 变成历史粘贴；粘贴内容此后每轮都重读 |
| 3 | **单一需求源 = task-brief 文件**；派发只写 5 项：定位、brief 路径、跨任务接口、歧义裁决、报告路径 | 控制器转述需求出错 |
| 4 | **实现者禁派子 agent，尤其禁派审查者** | 曾出现“多一个审查席位、成本翻倍、裁决无效” |
| 5 | **审查者只读 3 个文件：brief、report、diff 包** | 审查者自己跑 git、爬代码库、重跑整套测试 |
| 6 | **审查者“不信任报告”**：报告是未验证声明，自辩理由不降级问题 | 实现者给自己打分 |
| 7 | **控制器“不预判审查”**：禁止在提示里写“别报这个” | 为省一轮而压制真实问题 |
| 8 | **BASE 用派发前记录的 commit，永不用 `HEAD~1`** | 多提交任务被静默截断 |
| 9 | **账本 `progress.md` 是恢复地图**，首行写计划路径身份 | 压缩后重派已完成的整个任务序列（观察到的最贵失败） |
| 10 | **每个计划独占 workspace**（`.superpowers/sdd/<plan-basename>/`，带 `plan-path` 标记） | 读到别的计划的旧账本，跳过整段任务 |
| 11 | **preflight 冲突扫描**：任务对任务、任务自洽，输出表格而非结论 | 执行到一半才发现计划自相矛盾 |
| 12 | **模型按角色选，且必须显式写**（省略即继承最贵模型） | 用最便宜模型跑多步任务，轮数 2-3 倍反而更贵 |

模型选择要点：

- 机械实现（1-2 文件、计划已含完整代码）→ 最便宜层。
- 集成与判断 → 标准层。
- 架构与设计、最终整分支审查 → 最强层。
- **轮数胜过单价**：墙钟与上下文成本随轮数增长，最便宜的模型常需 2-3 倍轮数。
- 修复循环第 4-5 轮 → 至少升一档。

### 4.3 Fix Loop：有上限、有升降级、有裁决

- **触发**：spec ❌、任一 Critical / Important、已确认的 ⚠️ 项。
- **第 1-3 轮**：resume 原实现者（上下文完整）。若宿主不支持续聊，则新派并带 brief + report + findings。
- **第 4-5 轮**：换更强模型的新实现者（“前一个试了 N 次，现在归你”）。
- **每轮都要**：实现者补测试证据（覆盖测试、命令、输出）→ 生成 `FIX_BASE..HEAD` 的**范围化复审**。
- **复审只做两件事**：逐条判 `ADDRESSED` / `NOT ADDRESSED`；只查本次修复 diff 引入的新破坏。范围外观察写入账本，不延长循环。
- **第 5 轮仍有问题 → 断路器**。控制器自行裁决，三种处置：
  - 审查者错或可争议 → 停放（`parked` + ruling）。
  - 真实但不承重 → 停放（ruling 说明真实且延后）。
  - 真实且承重（后续任务依赖，或暴露计划缺陷）→ 裁决最小改动，写账本，带入下一任务派发。
- **禁止**：控制器自己动手修（污染上下文、跳过审查）、静默丢弃问题（每次裁决必须进账本）。

### 4.4 自治与停止条件

- **连续执行**：任务之间不问“要继续吗”，不发进度总结。
- **裁决，不停摆**：冲突、歧义、计划缺陷由控制器裁定，账本记
  `Ruling: <决定> — <理由> — <错了的代价>`。
- **只有 4 件事能让流程停下**：
  1. 不可逆或破坏性操作
  2. 安全敏感操作
  3. 工作区外的副作用（合并、推共享分支、发布）
  4. 计划坏到每条路都是猜测
- 收尾时把账本里**每一条 Ruling** 原样列给人类。这是人类唯一能看到“代理替你做了哪些决定”的地方。**死在 workspace 里的裁决 = 秘密决定。**

### 4.5 最终整分支审查

- 用 `review-package MERGE_BASE..HEAD`，派**最强模型**。
- 有问题 → **只派一次修复子 agent**（不是每个问题一个），然后**恰好一次**范围化复审。
- 没有第二轮修复波。残余的承重问题交给人。
- Minor 不进修复波，只进账本和 “Deferred minors” 清单。
- 审查者的 “Declined to judge” 列表必须由控制者逐条裁决。
- 审查者按“用户实际得到什么”重新分级，而不是按“spec 有没有提到这个输入”。

### 4.6 两个执行器的关系

| 维度 | subagent-driven-development | executing-plans（内联） |
|---|---|---|
| 实现者 | 每任务新上下文 | 当前会话自己 |
| 审查 | 每任务一次 + 分支末一次 | 仅分支末一次 |
| 成本 | 高（每任务 + 每审查一份上下文） | 低（一份上下文 + 一个审查） |
| 共享 | 同一 workspace、同一账本格式、同样的账本 / 裁决规则 | 同左 |

账本格式统一，所以**执行中途可以换执行器并从同一账本恢复**。

内联执行的补偿机制：brief 是 spec，账本是记忆，TDD 是每任务的门，末尾审查者是第二双眼睛。

### 4.7 账本行格式

```
# SDD ledger — plan: <plan file path>          （首行身份）
Pre-flight: <冲突扫描表 / no shared interfaces>
Task <N>: complete (commits <base7>..<head7>, review clean)
Task <N>: complete (commits <base7>..<head7>, <K> parked)
Task <N>: fix round <R>/5 (<X> addressed, <Y> open — ...; commits <a7>..<b7>)
Task <N>: minor (deferred): <one-liner>
Task <N>: parked — <finding> — Ruling: <why the code stands>
Task <N>: Ruling: <what you decided> — <why> — <cost if wrong>
Final: fixed <finding> — <test name> RED→GREEN, suite <N>/<N>
Final: minor (deferred): <one-liner>
```

---

## 5. 为什么这套设计能正确运行

六条因果链：

1. **入口强制注入 → 技能才会被用。**
   `SessionStart`（startup / clear / compact）hook 把 `using-superpowers` 全文作为 `additionalContext` 注入。没有这层 bootstrap，技能只是磁盘上的死文件。README 的验收测试只有一条：干净会话发 “Let's make a react todo list”，必须自动触发 brainstorming。

2. **description 只写“何时用”，绝不写“怎么做” → 避免摘要替代正文。**
   实测：描述写“任务间做 code review”时，agent 只做一次审查，忽略技能里“spec 合规 + 代码质量”两阶段。改成纯触发条件后，agent 才会读流程图。这是“技能发现优化（SDO）”的核心。

3. **每条纪律都配“合理化对照表 + 红旗清单 + 字面即精神” → 堵住压力下的自我说服。**
   TDD、verification、SDD 都带 `Excuse | Reality` 表。写技能的元技能还区分**“形式匹配失败类型”**：
   - 明知故犯 → 禁止 + 合理化表（有效）
   - 输出形状错 → 正向配方 / 契约（禁止条款反而更差）
   - 缺元素 → 模板里加 REQUIRED 槽位
   - 有条件行为 → 写成可观察谓词的条件句
   另外两条硬规则：**不加“除非重要”这类细微豁免**（实测一个 nuance 从句就把稳定配方降成噪声）；**豁免条款不会限定作用域**。

4. **上下文隔离 + 短契约回传 → 控制器能长时间自主。**
   子 agent 只回“状态 / 提交 / 一行测试 / 报告路径”，细节落在文件。审查者只读一个 diff 包。控制器不粘贴历史、不预判、不自己修。于是控制器上下文能撑住几十个任务。

5. **文件化 + 账本 → 抗压缩、可恢复、可审计。**
   `.superpowers/sdd/<plan>/` 里 brief、report、diff、ledger 全是文件，且被 `.gitignore` 排除（含自忽略的 `.superpowers/sdd/.gitignore`）。压缩后信任账本和 `git log`，不信任记忆。

6. **明确的终止条件 + 裁决机制 → 既不无限循环，也不无限等待。**
   5 轮上限 + 断路器 + 4 个停车条件 + “裁决而非停摆”。每个循环出口都要求留下账本行，所以“放弃”永远不是静默的。

### 5.1 三个支撑脚本（唯一事实源）

| 脚本 | 作用 | 要点 |
|---|---|---|
| `sdd-workspace PLAN` | 解析并创建某计划的 workspace，打印绝对路径 | 按计划 basename 建目录；用 `plan-path` 标记区分同名计划；`-C DIR` 支持其他 worktree；Windows 下输出 `C:/...` |
| `task-brief PLAN N` | 用 awk 抽取第 N 个任务全文到一个文件 | 任务标题必须用英文 `Task` + 含数字的 ID；识别未闭合代码围栏并拒绝截断；找不到时列出“像任务”的标题 |
| `review-package PLAN BASE HEAD` | 生成提交列表 + stat + `-U10` 完整 diff 到文件 | 强制 `BASE` 是 `HEAD` 祖先且区间非空（否则退出码 3）；按区间命名，修复后复审得到新文件 |

共同原则：脚本是唯一事实源，控制器不手抄 git 命令，diff 永不进入控制器上下文。

---

## 6. 元层：技能如何被开发

编写技能遵循与代码 TDD 相同的循环（`writing-skills`）：

- **铁律**：没有失败的测试，不许写技能。新建和修改都适用。
- **RED**：不带技能跑压力场景，逐字记录 agent 的合理化说辞。
- **GREEN**：只针对这些说辞写最小技能。
- **REFACTOR**：找新说辞、加反例、再测，直到打不动。
- **微观措辞测试**：5+ 次重复、必须有“无引导对照组”、程序打分后还要**人工读每一条命中**（模板回声和反例引用会伪装成命中）。“5 次得出 5 种解释”说明措辞没有约束力。
- **行为评估**：真实 CLI 会话 + Gauntlet QA + 确定性后置检查（`evals/`，Quorum 驱动）。改技能内容必须附前后对比证据，不得随意改 “Red Flags 表 / 合理化列表 / your human partner 措辞”。

---

## 7. 可借鉴要点

对本仓库的 agent 实践，优先吸收以下 7 点：

1. **bootstrap 注入** — 把“技能使用规则”通过 SessionStart 注入，而不是靠人记得。
2. **description 只写触发条件** — 避免模型用摘要替代正文。
3. **文件交接替代粘贴** — brief / report / diff 三件套，控制器上下文只做协调。
4. **账本驱动恢复** — 一行一任务、含 commit 区间，压缩后可续。
5. **范围化复审模板** — 只判“问题是否解决 + 修复是否引入新破坏”，防止审查漫游。
6. **“裁决，不停摆” + 4 个停车条件** — 自治能否真正跑完的关键。
7. **技能即代码** — 新技能先跑基线失败场景，再写内容，再微观测措辞。

---

## 一句话总结

Superpowers 把“让 agent 自主完成长任务”拆成三层：**入口强制触发**（hook + 只写触发条件的描述）、**上下文经济学**（文件交接 + 短契约 + 角色化模型）、**可恢复的证据链**（brief / report / diff / ledger + 有上限的修复循环 + 必须上账的裁决）。SDD 只是这三层在“计划执行”上的具体装配。
