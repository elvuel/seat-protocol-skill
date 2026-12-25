# DRILL — 失败升级阶梯（five-rung ladder）证伪报告

日期 2026-12-25 · 对象：拟入规则 9 的五 rung 阶梯 · 方法：四切面并行（逐 rung 证伪 / 与现有规则冲突 / 同因可判定性 / 对抗与 WHY.md 门槛），无实现代码，纯 spec 推演。

## 被审对象

1. 首败 → 重派，note 带 `failed-because:`
2. 二败同因 → 不派新席，杠杆改为改 spec/criteria 或拆任务
3. 二败异因 → 再重派一次，计数 +1
4. 计数到顶（每席 2 次重派）→ 升级给人，附两条 `failed-because:`
5. 轮级断路器：一轮 ≥3 失败席 → 暂停开新席

## 发现

**F1 计数器没有合法归宿。** note 归档即被规则 6 拷贝、规则 7 删目录；dispatcher 不受监控；`.seat-protocol.md` 无计数字段。rung 2–5 因此不可验证。唯一 git-tracked 的载体是 `docs/seat-progress.md`。

**F2 重派覆写自己的证据。** 归档路径 `<round>/<seat>.diff` 一席一份、无 attempt 后缀；同轮重派的新席闭合时写同一路径，销毁 attempt 1 的 `failed-because:`。rung 4 的"两条线"因此无 durable 来源。

**F3 继承与删除打架。** 规则 9 说新席继承 note，note 在 `seat-<seat>/` 下且规则 7 删之；重派若复用席位名则 F2 触发，若改名则继承路径已失。

**F4 dead ≠ failed。** 声明死的席位不写 exit 行，故无 `failed-because:`；rung 1 前置不满足，rung 4 的双线升级不可能；rung 5 未说死席算不算。

**F5 两个计数无交互。** rung 4 按席、rung 5 按轮内席位数；一席败两次不触发 rung 5，三席各败一次触发 rung 5 而未碰 rung 4 上限。

**F6 rung 2 与规则 9 矛盾且无送达通道。** "不派新席"对撞规则 9 的"可重派"；其替代杠杆（改 note）没有通道——规则 8 只发差异（write domain、criteria、adjacent-commit），改 note 到不了席位。

**F7 rung 2 改错文件。** notes.md 是席位的 breakpoint（规则 2），criteria 是 dispatcher 的（规则 5）。rung 2 把两者捏在一起；dispatcher 改活席的 note 是第二个写者，而 Line protocol 的 append-only 禁改清单不含 notes.md，故无规则禁止——活席从 breakpoint 恢复时会重读一份自己没写过的 spec，且无"谁改的"标记。

**F8 rung 5  stalls 且无出口。** 暂停开新席与并发上限的"excess queues"不可区分；无 resume 条件、无标志位，dispatcher 重启即重开席；对活席沉默。

**F9 同因不可机械判定。** 自由文本既会一错两写（`ModuleNotFoundError` vs `KeyError` 同一缺失 helper），也会两错同写（`pathspec did not match` 既可能手误也可能 `core.longpaths=false`）。可判定性只来自闭枚举 + 稳定 anchor，二者缺一不成立。

**F10 计数器键在席位名上每 rung 重置。** 重派改名（`api-adapter`→`api-adapter2`），任何按席位名的计数归零。

**F11 rung 3 误杀收敛席位。** 每次重派修掉旧错冒出新错（typo→tone→CTA）是收敛，cap=2 在第三次掐停它。

**F12 rung 4 交证据不交决策。** 两条线告诉人"坏了什么"，不告诉"做什么"；真正的选择（amend/split/re-scope/abort）是 rung 2 的杠杆。

**F13 WHY.md 门槛。** rung 1 有事故背书（失败席没人接、写域不释放）；rung 2–5 无事故、无 qa-report 背书。按"加一条，就要能说出它挡过哪次坑"，它们是 policy 而非 recovered accident。

## 修订阶梯（v2）

- `failed-because: <code> <anchor>`，code ∈ {criteria|domain|dep|env|spec|unknown}，anchor = plan 任务 id / criterion id / 文件+符号。由**失败席**写；缺失或畸形记 `unknown`（悲观默认，永远不等于任何值，故走 rung 3）。
- 计数键 = `plan:` 行的任务/写域身份，**不是席位名**（修 F10）。计数落在 `docs/seat-progress.md` 的附加字段（修 F1；git-tracked，跨重启/暂停/harness 切换存活）。
- rung 1：重派，context pack 带 `retry-of: <key>`，席位自知是重试（修 F3 的继承语义）。归档路径加 attempt 后缀 `<round>/<seat>.<n>.diff`（修 F2）。
- rung 2/3：**删掉同因/异因 split**（F9 不可判定、F11 误杀收敛）。二败同 key → 杠杆改为 dispatcher 改 **context pack 的 criteria**（不是 note；修 F6/F7），或拆任务；note 编辑仅在席位关闭或判死后合法，并带 `spec-amended-by: dispatcher`。
- rung 4：每 key 2 次重派到顶 → 升级，包内附**已试杠杆 + dispatcher 推荐**（修 F12）。
- rung 5：轮内 ≥3 失败席**或** `failed-because` 的 code+criteria 碰撞 → 暂停开新席；写 `round <n> paused` 到 seat-progress.md；杠杆 applied 或人 resume 即解除（修 F8）。死席不计入失败席，单独计（修 F4）。

## 判定

按 WHY.md 门槛：rung 1 与 v2 的 rung 4/5 可 ship（ rung 1 有事故背书；4/5 标注为 untested guardrail）。rung 2/3 的 split 删除。立即升级（任何失败即给人）仅在.accept 人.monitor 每席时才是对的默认；否则 v2 是更便宜的默认。

未覆盖：阶梯无实现代码，故 conformance 无对应场景；入规则 9 时须按 README 的 revision discipline 附证伪场景（本报告 F1–F13 即素材）。