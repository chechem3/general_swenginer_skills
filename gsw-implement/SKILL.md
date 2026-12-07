---
name: gsw-implement
description: "USE WHEN a person wants an agent to implement an approved plan or a class S small item. Triggers: 'implement', 'start coding', 'do it', '实现', '开发', '开干', '动手'. This is the ONLY path to change code or artifacts: requires the plan locked (status Locked, set by gsw-approve), creates the feature branch from the default branch, works test-first inside the plan's Decision, and writes a how-it-was-implemented report into the plan's attachment folder. Never changes the plan itself."
---

# gsw-implement

生命周期：工作于 `Locked` 计划（计划状态不变，`Done` 由 gsw-ship 标记）。
方案先行的实现闸门：只实现已被 gsw-approve 锁定的计划，没有例外。

## 步骤

1. 找到工作：这个人给的 slug，或列出 `status: Locked` 的计划让他选；
   class S 小项：一个跟踪项 ID + 一句话目标，无计划文件。
2. 读计划（`doc/plans/records/<file>`，本地落后先 pull；没有远端就跳过 pull）。状态必须是 `Locked`；
   `Draft`（方案没锁定）就停下："先用 gsw-approve 评审锁定，批准前只做方案"；
   `Idea`（设计没写完）就停下："先用 gsw-plan 把 Decision、验收检查和步骤写好"。
   class S 跳过这一步。
3. 从最新的默认分支切工作分支：
   `git switch -c <type>/<tracker>-<slug-words-with-dash>`（tracker 无则 `pending`；
   字符限 `a-z`、`0-9`、`-`）。`<type>` 按工作性质选：`feature/` 新功能或新文档；
   `bugfix/` 修错误行为或错误文档内容；`refactor/` 重构、清理、性能、文档重组。
   只为某个发布修的从 `release/vX.Y` 切出。已有该分支就接着用。
   默认分支要先是最新的：有远端就先 `git fetch` 并把它更新到远端最新；**没有远端
   （`git remote -v` 为空的本地仓库）就直接用本地默认分支**，不 pull、不推。
4. 读 `## Decision`、`## Detailed design`（如有：技术栈、目录结构、模块划分照它来）、
   `## Acceptance checks`、`## Steps`，把工作拆进 harness 的 todo 列表；实施细节
   不写进计划文件。你写的文本用计划的 `language`。
5. 测试先行：先写验收检查或一个会失败的测试，再写实现。
6. 小步提交，用这个人的 git 身份，trailers：`Plan: <slug>` 与 `Item: <tracker>`。
   有远端就把工作分支推上去；**没有远端的本地仓库只做本地提交**，不推。
7. 若 Decision 必须改，或要偏离 `## Detailed design` 定下的技术栈、目录、模块划分：
   停下，让这个人用 gsw-plan 修改计划，再回来继续。
8. 验收检查全过后，写一份**实现报告**（怎么做的）：
   - 路径：计划的附件夹里 `doc/plans/records/<计划文件名去 .md>_plan/implementation.md`
     （附件夹不存在就建）。用计划的 `language`。
     class S 没有计划文件、没有附件夹，报告写 `output/YYYYMMDD_HHMMSS_<tracker>/implementation.md`
     （`output/` 不进 git）。
   - 内容：
     - **做了什么**：一句话结论 + 功能点清单，逐条对上验收检查的 ID。
     - **怎么实现的**：关键流程——谁调谁、数据怎么流；必要时一张 Mermaid
       流程图或时序图。
     - **落点**：新增与改动的文件、模块，关键位置写 `file:line`。
     - **与计划的偏差**：实际做法和 `## Decision` / `## Detailed design` 不同的地方，
       以及为什么。
     - **怎么验证**：跑什么命令、预期输出是什么。
     - **遗留**：已知限制、没做的部分、后续可以做的事。
   - 报告要独立可读：没读过计划的人也能看懂，不写"如上所述""见上文"这类回指。
   - 单独提交这一份报告（提交只含这个文件），信息形如 `impl(<slug>): report`，
     trailers `Plan: <slug>`、`Item: <tracker>`。有远端就推上去。
9. 回复：报告路径 + "下一步：gsw-ship"。

## 不要

- 不做 Decision 之外的工作；不改计划未点名的契约、阈值、外部行为。
- 功能分支不改计划文件本身（`doc/plans/records/<计划文件名去 .md>.md`）与
  `doc/plans/INDEX.md`；唯一允许动的是本计划附件夹里的实现报告
  （`doc/plans/records/<计划文件名去 .md>_plan/implementation.md`）。计划的改动
  走 gsw-plan。
- 报告不替代验收检查：验收检查照样逐条跑，报告只是把结果与做法记下来。
- 有远端时不合并、不打 tag、不推默认分支（本地仓库没有远端时，合并由 gsw-ship 做）。
