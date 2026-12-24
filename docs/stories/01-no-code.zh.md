# Story 01 — 纯文本仓库：把规范本地化成简体中文并写出运维 runbook

## 前提

`<repo>` 只有散文：`spec.md`（英文）、`zh/spec.zh.md`（简体中文本地化，做了一半），没有测试、没有构建。调度器开第 4 轮（`<prefix>` = `r4`，心跳 N=3，死亡阈值 5m，历史开启且为 ride 模式，code-index 关闭，retain-rounds 20，本机 reclaim 串行），开两个座位：`zh-spec` 拥有 `zh/spec.zh.md#§1-§4`，`runbook` 拥有 `docs/runbook.md`。发给 `runbook` 的上下文包，逐字如下：

```
round 4 | seat runbook | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch main | write-domain docs/runbook.md | criteria human: on-call lead reads runbook end-to-end and samples 2 of 3 procedures against spec.md
commit-prefix r4 | heartbeat N=3 | death-threshold 5m | temp-dir <repo>/.seat-tmp | history ride
retain-rounds 20 | code-index off | producers none | live-seats zh-spec | reclaim serialised
constraints 简体中文, ≤400 lines | adjacent-commit 3f9a2c1 | do-not-touch spec.md, zh/spec.zh.md
```

## 提示词 / Prompts

**调度器 → 载体 agent（开轮）**

```
用 seat-protocol。在 <repo> 开第 4 轮，temp 走仓库内分支
<repo>/.seat-tmp，历史开启且为 ride 模式，code-index 关闭，
retain-rounds 20，本机 reclaim 串行。开两个座位：zh-spec 负责 zh/spec.zh.md#§1-§4，
runbook 负责 docs/runbook.md。把两份上下文包发给我。
```

**调度器 → 座位 `runbook`**

```
round 4 | seat runbook | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch main | write-domain docs/runbook.md | criteria human: on-call lead reads runbook end-to-end and samples 2 of 3 procedures against spec.md
commit-prefix r4 | heartbeat N=3 | death-threshold 5m | temp-dir <repo>/.seat-tmp | history ride
retain-rounds 20 | code-index off | producers none | live-seats zh-spec | reclaim serialised
constraints 简体中文, ≤400 lines | adjacent-commit 3f9a2c1 | do-not-touch spec.md, zh/spec.zh.md
```

**调度器 → 座位 `zh-spec`**（轮级字段已在本轮发过一次）

```
round 4 | seat zh-spec | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
write-domain zh/spec.zh.md#§1-§4 | criteria human: spec owner reads §1-§4 against spec.md
adjacent-commit 3f9a2c1 | do-not-touch spec.md, docs/runbook.md
```

**操作者 → 座位 `runbook`（暂停）**

```
进变更窗口了，暂停。把 phase=paused 写进你的 note。
```

**操作者 → 座位 `runbook`（恢复）**

```
窗口 09:41:50 关了——从你的 note 续。
```

**操作者 → 调度器（收尾）**

```
runbook 座位做完了，关掉它。
```

**调度器 → 新座位（失败后重派）**

```
重派 runbook。继承 .seat-tmp/seat-runbook/notes.md，从 T2 续；
重启流程必须对齐 spec.md#§5.3。
```

## 时间线

**09:02–09:04，两个座位同时开。** `zh-spec` 先写它的 note（规则 2）：

```
still-referenced: spec.md, docs/runbook.md
plan: T1 translate §1-§2; T2 translate §3-§4
```

`runbook` 写 `<repo>/.seat-tmp/seat-runbook/notes.md`：

```
still-referenced: spec.md, zh/spec.zh.md
plan: T1 skeleton; T2 restart procedure
```

然后启动心跳（规则 3）——调研是静默的，所以它报 `expect`：

```
2026-12-24T09:03:40+0800 phase=research expect=10m
2026-12-24T09:14:02+0800 phase=skeleton task=T1:open
2026-12-24T09:20:41+0800 phase=skeleton task=T1:done
2026-12-24T09:21:05+0800 phase=procedure task=T2:open
2026-12-24T10:18:12+0800 phase=procedure task=T2:done
2026-12-24T10:22:00+0800 phase=report
```

**09:33，暂停。** 操作者进变更窗口；座位把 `phase=paused` 写进 note，让暂停和卡死可区分，**09:41:50** 恢复——断点是 note，不是记忆。

**09:38，跨域请求（规则 1）。** runbook 需要指向 `zh/spec.zh.md#§2-术语表` 的链接，那个锚点归 `zh-spec`。它问调度器；批准被写下并追加到 runbook 的上下文包——它从不去改别人的行。

**09:44，增量读（规则 4）。** 不重读 `spec.md`：`git diff 3f9a2c1 -- docs/runbook.md` 加一次单节读 `spec.md#§5`。

**09:52，失败并重派（规则 9）。** on-call 负责人的通读发现重启流程与 `spec.md#§5.3` 矛盾。没有通过的出场行；note 交给调度器，调度器重派同一个座位 `runbook`，继承同一份 note，从 `T2` 续。

**10:05，通过并提交（规则 5）。** 人工可检的准则达成。座位以覆盖方式把 diff 写进 `seat-runbook/diff`，只暂存自己的写域，核验，提交：

```
git add docs/runbook.md
git diff --cached --name-only   # docs/runbook.md only
git commit -m "r4/runbook: operator runbook, restart procedure per §5.3"
```

调度器收尾，往 `docs/seat-progress.md` 追加一行（规则 5 格式，`<dur>` 由首条 hb 09:03:40 到末条 10:22:00 算出 = 4700s）：

```
2026-12-24T10:22:31+0800 4 runbook 4700 2/2 pass operator runbook — 7c41e0b
```

**10:23，归档与清理（规则 6–7）。** diff 与 note 进 `docs/seat-diffs/4/runbook.diff` 和 `.notes.md`；`seat-runbook/` 被删。`zh-spec` 在 09:47 已关，它的目录是候选，但 `runbook` 的 note 还在引用它——双触发条件不满足，所以 reclaim 延后（规则 12）：

```
python impl/python/seattemp.py gc -Seat zh-spec -RunningSeats runbook   # deferred: runbook live
```

**10:26，历史（规则 10）。** 历史开着，`docs/seat-log/2026-12.md` 里有：

```
2026-12-24T09:03:40+0800 start runbook start localize runbook
2026-12-24T10:22:00+0800 exit runbook exit pass docs/runbook.md
2026-12-24T10:24:00+0800 exit zh-spec reclaim <repo>/.seat-tmp/seat-zh-spec -
```

**可观测性。** 调度器查归档 note 的 `plan:` 行（`T1 skeleton; T2 restart procedure`）数 done/total，每个 `<dur>` 都由首末 hb 的 `<ts>` 算出——绝不用 mtime。code-index 保持关闭：写域是纯散文，没有代码可索引（规则 11）。

## 规则映射

1: 按 `#§` 锚点分域 + 跨域需书面批准 · 2: notes.md 带 `still-referenced:`/`plan:`，`phase=paused` + 恢复 · 3: `<ts>` 心跳，调研报 `expect=`，`task=T2:open|done` · 4: 节级 diff 读 · 5: 人工可检档、暂存文件核验、进度行 · 6: `docs/seat-diffs/4/runbook.{diff,notes.md}` · 7: 归档后删座位目录 · 8: 包里是 SKILL.md 绝对路径 · 9: 失败 → 重派并继承 note · 10: seat-log 里的 start/exit/reclaim 行 · 11: code-index 关闭，域内无代码 · 12: reclaim 延后，双触发未满足。