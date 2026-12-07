---
name: gsw-plan
description: "USE WHEN a person wants to record a new idea, feature thought, or problem, or turn it into a design ready to implement. Triggers: 'capture this idea', 'new idea', 'write the plan', 'design this', 'detailed design', 'architecture diagram', 'tech stack', 'note this idea', '记录想法', '新想法', '写计划', '做设计', '详细设计', '架构图', '技术栈', '目录结构', '记一下这个想法'. Creates doc/plans/records/YYYYMMDD_<slug>.md, fills Why and options first (status Idea), then Decision, a Detailed design when the work is structural (tech stack, architecture diagram, directory structure, modules and data structures), Acceptance checks, and Steps (status Draft). Does not code."
---

# gsw-plan

生命周期：— → `Idea` → `Draft` → `Locked`（`Locked` 由 gsw-approve 标记，`Done` 由 gsw-ship 标记）。

一个计划文件三个阶段：先**记录**（`Idea`），再**成稿**（`Draft`），批准后由 gsw-approve
**锁定**（`Locked`）。方案先行：`Locked` 之前不改任何代码与产物，只做方案、方案写在
plans 里；实现必须等 gsw-implement 在 `Locked` 计划上做。这个人只要记录就到
第 5 步停下；想继续设计就接着做完。两次可以在同一个会话里，也可以隔天补成稿。

成稿有两层。`## Decision` 定对外行为与关键取舍；工作涉及结构（新起项目或工具、模块
划分、引入新技术栈）时还要做**详细设计**（`## Detailed design`：技术栈、架构图、目录
结构、模块与数据结构），和 Decision 一起评审、一起锁定。

## 步骤

1. 从这个人的话里取想法；如果给了聊天/文档链接且本机有对应 CLI，读取其内容再用。
   任何语言都可以。
2. 提议一个简短 slug（小写字母、数字、`_`）、标题和计划语言。计划语言跟随这个人当前
   消息的语言：中文表达就整份文档用中文（`title`、`summary`、Why、Decision、验收检查、
   Steps 全部中文，不做英文兜底），英文表达就全用英文；仅当这个人明确点名语言时才用
   点名的语言。章节锚点（`## Why` 等）和 slug 格式保持固定，不随语言变。
   只在它们不明确时用一个问题确认。
3. 创建 `doc/plans/records/YYYYMMDD_<slug>.md`（目录不存在就先建），内容为模板：

   ````markdown
   ---
   title: <标题>
   summary: <一行摘要>
   status: Idea          # Idea / Draft / Locked / Done
   class:                # S / M / L（成稿时填）
   type:                 # research（研究类，走 gsw-research）或留空（实现类）
   language: <en|zh>
   packages: []
   requirements: []
   tracker: pending
   mr:                   # gsw-ship 开完 MR/PR 后填链接
   ---

   ## Why

   ## Ideas and options

   ## Decision

   ## Detailed design

   ## Acceptance checks

   ## Steps

   ## Result
   ````

4. 只填：`## Why`（问题与触发来源，用这个人的原话，中文原样保留，附链接）和
   `## Ideas and options`（这个人点名的选项，一行一个）。不要发明设计。
   主题明显是研究类（梳理/调研/对比，产出是认识不是代码）就在 front matter
   置 `type: research`。
5. **记录到此为止时**：更新 `doc/plans/INDEX.md`（slug、标题、状态、下一步），提交并推送
   （提交只含 `doc/plans/`，信息形如 `plan(<slug>): idea`）；**仓库没有远端
   （`git remote -v` 为空的本地仓库）就只做本地提交，不推**。回复文件路径和
   下一步（实现类"继续用 gsw-plan 成稿"；研究类"用 gsw-research 执行"）。然后停。
6. **成稿**：`type: research` 的计划到此为止，回复"用 gsw-research 执行"。
   实现类先定级——
   - **S**：单模块内的缺陷修复或重构，不改契约、阈值、外部行为。告知：无需计划，
     直接用 gsw-implement 做一个小工作项（tracker + 一句话目标）。到此为止。
   - **M**：单模块新功能。**L**：跨模块、契约/接口、阈值、外部行为变更。
7. 问之前先看清现状（只读）：读这次会碰到的代码、配置与文档，以及相关的研究产出
   （`doc/research/`）；看本机与项目里已有的技术栈及版本、现有目录与模块；数据和
   环境能量就实测。查得到的自己查，只问剩下的，一次一问，并附你的建议答案：选定的
   选项及理由；后果；受影响的 `packages`；技术栈与架构取舍（用不用框架、模块怎么分）；
   验收检查（写成可运行的命令或可判定的判据，含一个预期 `FAIL` 用例）。没得到回答就
   按建议答案继续，在计划里标"待确认"。
8. **详细设计**：M 或 L 命中下列情形之一就做——从零起项目或工具；新增、拆分模块，或改
   模块间的调用与数据流向；引入新技术栈、依赖或存储格式；这个人点名要详细设计、
   架构图、技术栈或目录结构。写之前读 `references/detailed-design.md`（一份填好的
   示例），照它的深度写进 `## Detailed design`。小节锚点固定，内容用计划的 `language`：
   - `### Tech stack`：表，列为层面、选型、版本、用途、理由。沿用项目已有的栈，新引入
     的写备选；选之前核实版本与兼容性，能装、能构建就实测。每个选型用这个人能懂的话
     写它是什么、用来干什么——批准的人未必用过这些技术。
   - `### Architecture`：Mermaid 画组件图——模块、各自的职责、调用与数据流向、外部
     边界（使用者、系统、文件、网络）。主流程配一张时序图；有后台任务、并发或失败
     恢复的，各加一张。画不出来的连接就是还没想清楚的地方。
   - `### Directory structure`：只列关键目录，每个目录一句职责；标出测试、配置、
     生成物（不进 git）放哪。新项目列到第二层，已有项目只列新增与改动的部分。
   - `### Modules and data`：模块表，列为模块、职责、对外接口、依赖谁；关键数据结构
     （实体、持久化格式、配置形状；标识怎么生成、什么情况下会失效）。
   用不上的一节写一行"不涉及"及原因。架构图、模块表、目录结构要互相对得上：图里的
   每个模块，在模块表里有一行、在目录里有一个位置。图大到影响阅读就放附件夹，正文用
   相对路径引用。成的标准：实现者照着它就能起工程，不用再定用什么、放哪里、模块
   怎么连。
   给已有计划补详细设计：直接写进该计划，`Locked` 的先退回 `Draft`，提交信息形如
   `plan(<slug>): design`。不用做详细设计的计划，成稿时删掉 `## Detailed design`。
9. 写 `## Decision`、`## Acceptance checks`（表：ID、检查、期望结果）和简短的
   `## Steps`，用计划的 `language` 写全部内容（含 `title`/`summary`，不中英混排）。
   保留 `## Why` 里这个人的原文。front matter 填
   `class`、`packages`、`requirements`、`tracker`，`status` 置 `Draft`。
10. 更新 `doc/plans/INDEX.md`，提交并推送（提交只含 `doc/plans/`，信息形如
    `plan(<slug>): draft`）；没有远端的本地仓库只做本地提交，不推。
11. 回复：class、文件路径，做了详细设计的点明，下一步（用 gsw-approve 评审锁定）。

## 计划附件

- 计划的扩充材料与附件（接口表、架构大图、DBC 产物、评审记录、数据等）放同名附件夹
  `doc/plans/records/<计划文件名去 .md>_plan/`，正文用相对路径引用。
- 附件夹随计划走同样的提交规矩：单独提交，只含 `doc/plans/`。

## 不要

- 不写代码；这个人只说"记一下"时不强行成稿。
- 不给研究类（`type: research`）计划写 Decision、验收检查或 Steps；研究走
  gsw-research。
- 不发明这个人没认可的设计或跑不了的验收检查；按建议答案先写的取舍标"待确认"，不算定案。
- 一个计划只讲一个主题；新主题开新计划。
- 计划文件不在功能分支上写；提交只含 `doc/plans/`。
