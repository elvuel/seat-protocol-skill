# 不变量审计 — SKILL.md 隐含不变量的证明与反例

日期 2026-12-25 · 方法：四切面并行（liveness/timing、isolation/ownership、lifecycle/storage、ladder），共 31 条。每条给形式陈述 + 证明（引规则）或反例 beat。判定：HOLDS / HUA（holds-under-assumption，假设已点名）/ BROKEN。

## 判定表

### Liveness / timing（7 条，5 破）

| # | 不变量 | 判定 | 依据 / 反例 |
|---|---|---|---|
| L1 | 阈值内写 hb 的席位不被判死 | BROKEN | ping 不刷新 mtime，"a second" 未定义：T=5m，12:00/12:04 写 hb，dispatcher 12:05 ping、12:06 判死，席位仍活 |
| L2 | expect=E ∧ E>T ⇒ 不判死 | BROKEN | 死亡检查只读 mtime 不读 expect；expect=10m、T=5m 时 12:06 判死一个承诺沉默 10m 的席 |
| L3 | dur = ts_last − ts_first ≥ 0 | BROKEN | 时钟回拨：12:00 后接 11:58 的行 → dur=−120；规则未说取 min/max |
| L4 | 跨机器 in-line 时间戳使 dur ≥ 0 | HUA | %z 免疫 mtime/文件系统 skew，但不免疫席位时钟 skew（两席差 3m → −180） |
| L5 | paused 与 hung 可区分 | BROKEN | 死亡检查不读 phase：paused 席 12:07 被判死；hung 从来不是 dispatcher 的判定 |
| L6 | round 不复用 | HUA | 单调性靠 dispatcher 自觉；无唯一性检查、无持久化增量规则 |
| L7 | 每次 phase change 都有 hb 行 | BROKEN | "at every phase change" 规范但无执行；"at most every N" 与 "every N" 歧义，且无规则说 tick 在 phase change 时重置 |

### Isolation / ownership（8 条，2 破）

| # | 不变量 | 判定 | 依据 / 反例 |
|---|---|---|---|
| O1 | 同轮两活席区域不相交 | BROKEN | 无章节文件（CHANGELOG）两席都注册"top of file"，字面遵守、效果交错；规则 1 的"same-domain by request order" 本身许可同区域 |
| O2 | 共享区域锚点登记在 domains.md | HOLDS | 规则 1 的 split 子句构造性保证；缺口：跨域批准加区域却不登记 |
| O3 | commit 只触写域文件 | HUA | 验证单向：`git diff --cached --name-only` 只查完整性不查纯净性，`git add .` 能过 |
| O4 | 域外写必有先前书面批准 | HUA | 批准无人验证；席位既是写者又是检查者 |
| O5 | 席位名规范化 ⇒ 大小写不敏感 FS 不撞 | HUA | 字符集无大小写故单射；假设 FS 不剥尾字符（Windows 剥点/空格不剥连字符） |
| O6 | 叶席位 ≤2 且 spawn 必声明 | BROKEN | 声明无指定载体（不在 domains.md/config/pack 模板），未声明 spawn 对 cap 不可见；"leaf" 对阻塞父席未定义 |
| O7 | seat-progress.md 单写者 | HOLDS | 规则 5 点名 dispatcher；fails= 字段随 dispatcher 行进入，无第二写者 |
| O8 | pack 带三字段、轮级字段每轮一次 | HUA | 轮中开席的席位从未收到轮级字段；规则 8 的 fallback 覆盖"缺"不覆盖"从未发" |

### Lifecycle / storage（8 条，0 破）

| # | 不变量 | 判定 | 依据 |
|---|---|---|---|
| C1 | 归档先于删除 | HOLDS | checklist 步 2 先于步 4；规则 6 明文；runner 不触 seat-diffs |
| C2 | 账本键 = 注册席，仅 gc 移除 | HUA | 损坏子句静默截断（规则 12 明文许可），故严格读法下假 |
| C3 | 二次 gc 幂等 | HOLDS | entry=None → 各 no-op；N8 覆盖 |
| C4 | 双触发 | HUA | runner 只查消费者半边；生产者半边靠 dispatcher 调用时机；live 列表须完整准确 |
| C5 | 末席离场后 temp 尽 | HUA | 无壳末席的删除责任未指派（规则 7 说"末席删"，规则 12 说 dispatcher 代） |
| C6 | rotation 上界 | HUA | 无代码；靠项目级收尾；两次收尾之间无界 |
| C7 | 索引排除四路径 | HOLDS | 规则 11 逐字点名；N19 钉住 |
| C8 | 锁 30s 内释放或可破 | HOLDS | monotonic 死线 + mtime 陈旧破锁；wall-clock/mtime skew 为已知权衡 |

### Ladder（8 条，3 破）

| # | 不变量 | 判定 | 依据 / 反例 |
|---|---|---|---|
| R1 | 同因 iff code+anchor 相等；畸形不等于任何值 | BROKEN | 规则 9 说畸形"counts as unknown"，这**创建**了等价类：两席都写 `mood env x` → 都 coerce 成 unknown → A≡B，同因 rung 在无关联失败上触发。DRILL v2 有"永远不等于任何值"，SKILL.md 没有 |
| R2 | 计数键不随重派改名而变 | HUA | 键须是 plan 任务 id 而非写域——拆任务改写域会静默重置计数 |
| R3 | 计数跨重启/暂停/换 harness/判死存活 | HOLDS | 在 seat-progress.md，dispatcher 写、append-only、不 rotation |
| R4 | 升级包含已试杠杆 + 推荐 | HUA | 无 durable 杠杆字段（fails= 只带 key 与计数），依赖 dispatcher 不受监控的记忆 |
| R5 | attempt 路径单射 | HUA | n 的推导无规则；复用席位名的两次 attempt 都默认 1 则撞 |
| R6 | 暂停恰在杠杆 applied 或人 resume 时解除 | BROKEN | 只给充分不给必要；dispatcher 重启后重开席，无 checklist 项强制读 paused 行 |
| R7 | 死席不入计数、单独计 | BROKEN(半) | 排除靠"缺席"而非规则；"counted separately" 无字段无行无断言；轮级 ≥3 断路器根本不在规则 9 的成文里 |
| R8 | 阶梯终止 | HUA | F(k)→重派(c=1)→F(k)→重派(c=2)→cap→升级，有限；假设键不中途变（拆任务铸新计数）、升级不重入 |

## 场景映射

- L1, L2, L3, L5, O1, O3, O6, R4, R5, R6, R7 → uncodable（prose-only，无机器可检子句）
- R1（unknown 哨兵、畸形不解析）→ N20

## 合计

31 条：HOLDS 8 · HUA 12 · BROKEN 11（含 R7 半破）。

## 待修清单（按严重度）

1. L1/L2/L5：规则 3 加——ping 刷新死线；判死需满一个阈值间隔；死亡检查读 max(T, expect)；last phase=paused 免判。
2. L3/L4：规则 5 的 dur 取 min/max 而非首末位置。
3. R1：规则 9 补"`unknown` 永远不等于任何 reason"。
4. O6：给 spawn 声明指定载体（pack 加 `parent` 字段），并定义阻塞父席不计叶。
5. O1：无章节文件禁用 anchor 切分，改整文件单写者。
6. R6：dispatcher checklist 加"开席前读 seat-progress.md 的 paused 行"。
7. R7：把轮级 ≥3 断路器写进规则 9，并给死席一个计数行。
8. R5/R4：规定 n 的推导为 per-(round,seat) 单调；升级包加 `lever=` 字段。
9. O3：staging 检查加反向断言（非写域文件不得 staged）。