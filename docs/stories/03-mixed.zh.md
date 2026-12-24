# 故事 3 — 混合型目标目录：一个 CLI 开关同时落在代码、散文与 schema 上

## 前提

仓库 `<repo>`，分支 `next`，第 7 轮，前缀 `r7`，相邻提交 `4b1e9ac`。开关 `--max-zoom` 必须同时落在三类产物上：代码（`src/cli.py`、`src/flags.py`、`tests/cli/`）、散文（`docs/usage.md`）和 schema（`schemas/config.json`）。两个座位：`cli-code` 负责代码与 schema，`usage-docs` 负责散文。

## 提示词 / Prompts

**调度者 → 编排 agent（开座位）。**

```
用 ~/.claude/skills/seat-protocol/SKILL.md 这个 seat-protocol skill。第 7 轮，前缀 r7，相邻提交 4b1e9ac，仓库 <repo>，分支 next。开两个座位：cli-code → src/cli.py, src/flags.py, tests/cli/, schemas/config.json，以及 usage-docs → docs/usage.md。写域横跨代码、schema、散文三类产物，所以按类别切分，不能只按路径切分。工作历史开启，用 ride-along 模式。代码索引只对 src 域开启；排除 docs/seat-diffs/、docs/seat-log/ 和 docs/seat-progress.md。
```

**调度者 → `cli-code`（座位包）。**

```
round 7 | seat cli-code | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch next | write-domain src/cli.py, src/flags.py, tests/cli/, schemas/config.json | criteria machine: pytest tests/cli + jsonschema validate schemas/config.json
commit-prefix r7 | heartbeat N=3 | death-threshold 5m | temp-dir <repo>/.seat-tmp | history ride
retain-rounds 20 | code-index on | producers none | live-seats usage-docs | reclaim serialised
constraints no new deps | adjacent-commit 4b1e9ac | do-not-touch src/server/*
```

**调度者 → `usage-docs`（只发差异；轮级字段已整轮发过一次）。**

```
round 7 | seat usage-docs | protocol: read ~/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
write-domain docs/usage.md | criteria human: docs owner samples the whole --max-zoom section for tone
```

**调度者 → `usage-docs`（跨域批准，书面）。**

```
批准。cross-domain: read schemas/config.json field tile.max_zoom (owner cli-code) — approved 14:09。只读，你不写这个文件。
```

**调度者 → `cli-code`（暂停）。**

```
暂停。往 <repo>/.seat-tmp/seat-cli-code/hb 写 phase=paused，notes.md 留在断点上。不要清目录。
```

**调度者 → `cli-code-b`（重派，续跑）。**

```
你是 cli-code-b，重派座位。你的笔记是 <repo>/.seat-tmp/seat-cli-code/notes.md —— 继承它，从断点续跑，不要从 T1 重来。
```

**调度者 → `cli-code-b`（收尾）。**

```
收尾。读 git diff 4b1e9ac -- src/cli.py src/flags.py schemas/config.json，按覆盖式写你的 diff，提交 r7/cli-code-b: add --max-zoom flag，然后报告，schema 报告按 路径+大小+哈希+一行摘要 给。
```

**调度者 → 项目级收尾（最后一个座位）。**

```
最后一个座位已收。两两比对 domains.md 并报重叠。跑合并态判据：两个机检判据对合并后的树取并集，外加一次抽样语气检查。回收消费者已离开的目录，删掉 .seat-tmp/，轮转 seat-diffs 与 seat-log。
```

## 第 7 轮

**开。** `domains.md`（由 shell 追加）：

```
cli-code → src/cli.py, src/flags.py, tests/cli/, schemas/config.json
usage-docs → docs/usage.md
```

**跨域请求。** `usage-docs` 需要 schema 字段的确切名字，那个字段在 `cli-code` 的域里。调度者书面批准，并追加到该座位的包上：`cross-domain: read schemas/config.json field tile.max_zoom (owner cli-code) — approved 14:09`。

**先写规格、暂停/续跑。** `cli-code` 写 `.seat-tmp/seat-cli-code/notes.md`：

```
still-referenced: src/cli.py, schemas/config.json
plan: T1 flag parser; T2 schema field tile.max_zoom; T3 tests
```

心跳（`.seat-tmp/seat-cli-code/hb`），事件驱动：

```
2026-12-18T14:02:40+0800 phase=start
2026-12-18T14:04:11+0800 phase=coding task=T1:open
2026-12-18T14:12:58+0800 phase=coding task=T1:done task=T2:open
2026-12-18T14:21:53+0800 phase=coding task=T3:blocked expect=5m
2026-12-18T14:22:05+0800 phase=paused
```

`T3` 卡在一个 pytest 失败上（缺默认值）。座位被重派为 `cli-code-b`，继承笔记；从断点 `14:38:10 phase=coding task=T2:done task=T3:open` 续跑，然后 `task=T3:done`、`phase=verifying`、`14:51:44` 时 `phase=reporting`。

**差异与提交。** `cli-code` 读 `git diff 4b1e9ac -- src/cli.py src/flags.py schemas/config.json`（增量），覆盖式写自己的 diff，提交 `r7/cli-code-b: add --max-zoom flag`。通过层级：机检 = pytest 绿 + `jsonschema` 校验；`usage-docs` 在一次人工可检的语气检查后提交 `r7/usage-docs: document --max-zoom`（文档 owner 抽整节）。进度行（调度者写）：

```
2026-12-18T14:48:41+0800 7 usage-docs - 2/2 pass document --max-zoom — 77ab0e2
2026-12-18T14:53:02+0800 7 cli-code-b 2944 3/3 pass add --max-zoom flag — 9c2f1d4
```

**收尾。** 合并态判据：两个机检判据对合并后的树取并集，外加一次抽样语气检查。`cli-code-b` 归档 `docs/seat-diffs/7/cli-code-b.diff` + `.notes.md`；它导出的 schema 报告是非文本，按规则 6 存为 `path .seat-tmp/seat-cli-code/schema-report.txt + 8412 bytes + sha256 3f9c2a… + summary: exported config schema with tile.max_zoom`。归档后清理删掉座位目录。`usage-docs` 还活着时回收被推迟（它要消费这份报告），到 `15:03:30` 才回收；第二次 `gc` 是空操作。代码索引只对 src 域开，排除 `docs/seat-diffs/`、`docs/seat-log/`、`docs/seat-progress.md`。工作历史（规则 10）记到 `docs/seat-log/2026-12.md`，按月压缩：

```
2026-12-18T14:02:40+0800 start cli-code start add --max-zoom flag
2026-12-18T14:53:02+0800 exit cli-code-b exit pass docs/seat-diffs/7/cli-code-b.diff
2026-12-18T14:48:41+0800 exit usage-docs exit pass docs/usage.md
```

## 节拍 → 规则

- R1：域按产物类别切分；跨域书面批准；收尾时跑合并态判据。
- R2：`still-referenced:` + `plan:` 笔记；暂停/续跑断点。
- R3：事件驱动 hb，带 `<ts>`、`expect=`、`task=` 转换。
- R4：增量 diff，不整读。
- R5：过才提交，机检 + 人工两级，进度行格式。
- R6：非文本产物按 路径+大小+哈希+摘要 归档。
- R7：归档后清理。R12：消费者在场时推迟回收，第二次回收幂等。
- R8：上下文包带 SKILL.md 绝对路径。R9：重派继承笔记。
- R10：工作历史开启、带 `<ts>` 行、按月压缩。R11：代码索引只对 src 开，排除项照办。
- 可观测性：plan 行、`task=` 转换、调度者算出的时长、done/total。