# 故事 02 —— 代码目标：Python 服务中的缓存淘汰

**前提。** 仓库 `<repo>`（FastAPI 服务）。调度器开启第 21 轮，开设两个座位：`cache-evict`（写域 `src/cache/*,tests/cache/*`）与 `api-adapter`（`src/api/*`）。配置 `.seat-protocol.md`：临时目录走仓内分支 `<repo>/.seat-tmp`，history 开（ride），code-index 开，心跳 N=3，死亡阈值 5m，retain-rounds 20。

## 提示词 / Prompts

**调度器 → 承载 agent**（开启本轮）。

```
使用 seat-protocol skill。第 21 轮，仓库 <repo>，临时目录走仓内分支 <repo>/.seat-tmp。开设两个座位：cache-evict（写域 src/cache/*,tests/cache/*）与 api-adapter（src/api/*）。history ride，code-index on，心跳 N=3，死亡阈值 5m，retain-rounds 20。两个写域用 shell 追加写入 .seat-tmp/domains.md，然后给每个座位发出它的 context pack。
```

**调度器 → 每个座位**（逐字 pack；`api-adapter` 换座位名、写域 `src/api/*`、验收标准 `pytest tests/api`）。

```
round 21 | seat cache-evict | protocol: read <repo>/.claude/skills/seat-protocol/SKILL.md rules 1-12 first, reply "read: yes"
repo <repo> | branch main | write-domain src/cache/*,tests/cache/* | criteria machine: pytest tests/cache
commit-prefix r21 | heartbeat N=3 | death-threshold 5m | temp-dir <repo>/.seat-tmp | history ride
retain-rounds 20 | code-index on | producers none | live-seats api-adapter | reclaim serialised
constraints no new deps | adjacent-commit 9f3c1ab | do-not-touch src/db/*
```

**调度器 → `cache-evict`**（跨域批准，回写并追加到它的 pack）。

```
cross-domain: src/api/rates.py#evict_key read-only, approved by dispatcher 2026-12-24T09:05:00+0800 —— 只读它，绝不写它。
```

**调度器 → `cache-evict`**（暂停，随后恢复）。

```
暂停：fixture 不稳定。往 hb 追加 2026-12-24T09:34:00+0800 phase=paused 后停下。
恢复：从 .seat-tmp/seat-cache-evict/notes.md 继续；追加 2026-12-24T09:36:05+0800 phase=coding。
```

**调度器 → `cache-evict`**（收尾审计）。

```
你已完成。把 diff 与 notes 归档到 docs/seat-diffs/21/cache-evict.*，用你的 hb 算出 dur 与 done/total，追加 docs/seat-progress.md，删除 seat-cache-evict/，然后以 live-seats api-adapter 执行 gc。
```

**调度器 → 承载 agent**（失败后重派）。

```
api-adapter 失败：pytest tests/api 红，evict_key 导入错误。没有 exit 行。以 api-adapter2 重派，继承 .seat-tmp/seat-api-adapter/notes.md，写域 src/api/*，验收标准 machine: pytest tests/api。
```

## 第 21 轮时间线

**R1 —— 开座（规则 1、8）。** 写域用 shell 追加到 `.seat-tmp/domains.md`：

```
cache-evict src/cache/*,tests/cache/*
api-adapter src/api/*
```

发给 `cache-evict` 的 context pack 就是上面那块：绝对路径的 SKILL.md、验收标准、相邻提交。

**R2 —— 跨域请求（规则 1）。** `cache-evict` 需要 `src/api/rates.py` 导出的 `evict_key()`。它向调度器申请；批准被回写并追加到它的 pack：`cross-domain: src/api/rates.py#evict_key read-only, approved by dispatcher 2026-12-24T09:05:00+0800`。

**R3 —— spec 先行（规则 2）。** `.seat-tmp/seat-cache-evict/notes.md`：

```
still-referenced: src/cache/store.py,src/api/rates.py
plan: c1 LRU eviction in store.py; c2 tests for eviction and hit-rate; c3 export evict_key hook
```

**R4 —— 心跳（规则 3）。** `.seat-tmp/seat-cache-evict/hb`：

```
2026-12-24T09:06:10+0800 phase=read expect=2m
2026-12-24T09:14:02+0800 phase=coding task=c1:open
2026-12-24T09:21:47+0800 phase=coding task=c1:done
2026-12-24T09:22:03+0800 phase=coding task=c2:open
2026-12-24T09:31:15+0800 phase=test task=c2:done
2026-12-24T09:31:40+0800 phase=coding task=c3:open
2026-12-24T09:33:40+0800 phase=commit task=c3:done
```

**R5 —— 暂停/恢复。** 座位卡在不稳定 fixture 上：追加 `2026-12-24T09:34:00+0800 phase=paused`，之后从笔记恢复并写 `2026-12-24T09:36:05+0800 phase=coding`，最后以 `2026-12-24T09:38:22+0800 phase=report` 收尾。

**R6 —— 增量 diff（规则 4）。** 只读自己的增量：`git diff 9f3c1ab -- src/cache tests/cache`；以覆盖式写入 `.seat-tmp/seat-cache-evict/diff`。

**R7 —— code-index（规则 11）。** 在读 `src/api/rates.py` 之前它查 `index_status`：索引时间 08:50，**早于**相邻提交 9f3c1ab（09:00）—— 失效，于是该文件回退到规则 4 的 diff。

**R8 —— 通过后提交（规则 5）。** `pytest tests/cache` 绿（机器可查层），然后做暂存检查：

```
git add src/cache/store.py tests/cache/test_evict.py   # rates.py 是获批只读，不暂存
git diff --cached --name-only
git commit -m "r21/cache-evict: add LRU cache eviction"
```

**R9 —— 收尾（规则 6、7、12）。** 调度器归档到 `docs/seat-diffs/21/cache-evict.diff` 与 `.notes.md`，随后查询归档笔记的 `plan:` 行取任务数，用首末 hb 算时长（09:06:10→09:38:22 = 1932s）与 done/total（3/3），追加到 `docs/seat-progress.md`：

```
2026-12-24T09:39:02+0800 21 cache-evict 1932 3/3 pass add LRU cache eviction — 4c7e91b
```

删除 `seat-cache-evict/`，然后回收：`api-adapter` 仍引用 `src/api/rates.py`，故规则 12 延后 —— `seattemp.py gc -Seat cache-evict -RunningSeats api-adapter` 在 api-adapter 离开前是空操作。

**R10 —— 失败与重派（规则 9）。** `api-adapter` 失败：`pytest tests/api` 红（`evict_key` 导入错误）。没有 exit 行；笔记交给调度器，以 `api-adapter2` 重派并继承 `notes.md`。

**R11 —— 工作史（规则 10）。** `docs/seat-log/2026-12.md`：

```
2026-12-24T09:06:10+0800 start cache-evict start add LRU cache eviction
2026-12-24T09:39:02+0800 exit cache-evict exit pass docs/seat-diffs/21/cache-evict.diff
2026-12-24T09:12:44+0800 start api-adapter start wire evict_key into rates router
2026-12-24T09:48:10+0800 exit api-adapter exit fail pytest tests/api red
```

## 节拍 → 规则

R1 规则 1+8（隔离、绝对路径 pack）；R2 规则 1（书面的跨域批准）；R3 规则 2（still-referenced/plan）；R4–R5 规则 2–3（hb、expect、task=、paused/resume）；R6 规则 4；R7 规则 11（相对相邻提交的新鲜度、回退）；R8 规则 5（机器层、暂存检查、前缀提交信息）；R9 规则 5–7+12（先归档后清理、调度器算 dur 与 done/total、延后回收）；R10 规则 9；R11 规则 10。