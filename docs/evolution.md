# seat-protocol 自我演进方案

日期 2026-12-25 · 来源：四切面专家讨论（信号来源 / 机制 / 治理与传播 / 防漂移），原文见各 agent 回报，本文是整理稿。

## 0 现状诊断

协议已经产出五类记录，但**四类从来没人读回**：`docs/seat-log`（默认关、月压缩）、归档 `docs/seat-diffs`（20 轮 rotation）、`docs/qa-reports`、`docs/stories`。唯一有真实读回路径的是 `docs/seat-progress.md`（checklist 0b 读 paused 行、规则 9 读计数）。

没有载体的一类教训：**dispatcher 自己的杠杆与推理**。`lever=` 只活在 context pack 里，随 dispatcher 上下文死；"协议不监控 dispatcher" 意味着试了什么杠杆、为何失败、推荐是什么，全部丢失。

成本面：SKILL.md 18,879 B，规则约 900 B/条。+1 条/轮 × 50 轮 → ~64 KB ≈ 16k tokens，每席每轮全读。2026-12-24 吸收裁定设的 18 KB 上限**已破**（18,879 > 18,432），且无度量。

## 1 信号层：让教训有载体

- **收席教训行**（扩规则 5+9）：调度员写 seat-progress 行时，若该行带 `fails=` 或结局 fail/aborted，行尾加 `lesson=<一句、带锚点>`。仍单写者 append-only，不新建文件。验证：场景断言带 `fails=` 的行必有 `lesson=`。
- **杠杆入档**（补 R4/F12 的缺口）：升级包的 `lever=` 同时落进 seat-progress 的 lesson 行，否则 dispatcher 的推理无家可归。
- 不选规则 10 的 seat-log 作载体：默认关、月压缩、记"谁跑了"而非"为什么"。

## 2 机制层：六个，按优先级

1. **收席教训行**（上）——便宜，立刻止漏。
2. **审计→场景覆盖率检查**（扩规则 6）：新 qa-report 落盘时，调度员归档顺带要求每条 BROKEN/HUA 映射到一个 N 编号或显式 `uncodable`+理由；场景 grep 审计报告断言"BROKEN 行数 ≤ 有场景行数"。防的是 2026-12-25 审计修完没回头补场景那类断链。
3. **规则预算**（扩 WHY 门槛 + 规则 3 成本旋钮）：加第 13 条必须同时给事故锚点 + 场景，否则并进现有规则；上限 12；场景数 `^\d+\. \*\*` ≤ 12。让进化可减。
4. **蒸馏席**（扩规则 10 的压缩节律）：项目级收尾且 seat-progress 累积 ≥3 条 `lesson=` 时开一个席，写域只有它提议的那一条规则改动。节律挂事件不挂日历（代理没有时钟）。
5. **自改席**（扩规则 1 写域定义）：写域 = SKILL.md 本身，在协议仓库守规则 1–12；一次只改一条、不许改管辖它自己的那条；只消费机制 4 的提案。递归有界。
6. **version + CHANGELOG**（扩规则 1 的单写者平铺文件）：frontmatter 加 `version:`，仓库加 CHANGELOG.md；回滚点就是 git。

**否决**：变异测试作常驻机制。对 N19/N20/N21 这类散文场景，变异即删断言字符串，机械可生成；只在改规则那一刻值钱，而那一刻本来要跑套件。做成机制 2 的可选脚本即可。

## 3 治理层：四件最小集

1. **Stamp**：SKILL.md frontmatter 加 `protocol-version` + body sha256；每个安装副本带 `.stamp`。
2. **Pin**：context pack 加轮级 `skill <stamp>`；一轮在自己的 stamp 上跑完，升级落在下一轮；drift 报告而非服从。
3. **规则单写者**：SKILL.md 对协议编辑单写者，禁止 anchor 切分——重编号在切分下不原子，两席可各持合法半份。每次改动须带场景。
4. **按 stamp 对账**：安装副本是缓存不是源；install 脚本比较并替换，绝不 merge；tagged repo 是唯一真源。

自指陷阱：closing audit 的 checklist 就住在被编辑的文件里。破法用 README 已有的证伪规则——conformance.py 是独立文件、独立写域，CI 是 dispatcher 无法在同一 commit 里重写的一方。

传播现状：`cp` 是全部机制。stamp + install 脚本 + diff-on-open 取代它；不用 hook（跨 harness 看不见 skill root）。

## 4 防漂移层

- **Trailer**：每条规则带 `accident: <qa-report#F>` 与 `covers: <code|anchor>`。退役须正面证据（该类 K 轮未观测 **且** 收席审计记"规则 N 被引、无违反"）；退役时删 prose、移入 `docs/retired-rules.md` 带事故 id，可重新挣回。
- **Dedup**：`docs/rule-index.md`：anchor/code → rule id → accident id；调度员 append 前 grep anchor。机器半：场景断言每个枚举 code 映射 ≥1 规则、每条规则点名 ≥1 事故——无事故 id 的新规则 CI 红。这是 WHY 门槛的可执行化。
- **一个 lint 挡三种漂移**：trailer 双向解析（每条规则的 accident 存在于 qa-reports、每个 failed-because code 映射到规则）、字节上限、WHY 的规则数等于 SKILL 的。同一 CI job。
- 三种最可能漂移：短语钉死的套件（改措辞即红、连断言一起改则不变量消失而套件绿）；尺寸 creep 无度量；无事故的新规则进来。

## 5 实施顺序

先 1、2、3（便宜、止漏、防膨胀）；4 是它们的消费者；5、6 在 4 出现后才值。治理四件与 stamp 可并行，因为它们是传播前提而非进化前提。

## 6 未启用备选：规则缓存（2026-12-27 记，未启用）

想法：席位是持久对象（写域 / notes / seat-diffs / ledger 跨住户存活），换专家不换席位，故规则或可不每席再读。裁定：作为模型对，作为缓存不成立——读是 per-occupant-context，新专家即空上下文；读的次数等于住户换班次数，不等于席位数。

备选做法三档：pack 内联全文（同 token、零新产物）；全局 cheat card（省约 80%，但成第二真相源，需一致性场景钉漂移）；标记段切法（SKILL.md 内 `<!-- seat-card -->` 圈席位局部段，pack 生成时切出，卡片是视图非副本，真相源唯一）。三份文件版省得多但维护贵，逆本协议低仪式气质，不取。

启用条件：住户换班频繁到 3.2k/席的成本真痛时，取标记段切法，不引入第二份文件。当前不启用。