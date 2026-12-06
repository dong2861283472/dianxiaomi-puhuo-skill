---
name: dianxiaomi-puhuo
description: 店小秘 Temu 半托管铺货总入口：先按任务路由到唯一需要的 reference，再执行 grab/judge/fill/repair/delete。用户说铺货、下一个、继续铺货、开单、填上架表、审核、归档时加载。
---

# 店小秘 Temu 半托管铺货 · 总入口（先看路由，不要通读 references）

> 本文件只做路由和硬边界。详细操作在 references；**一次只读命中的那一份**，不要通读全部。
> 工作目录 $PUHUO_HOME；入口 puhuo.mjs；目标：grab → judge → fill → 上传硬校验 + 归档；保存/发布由用户做。
> 浏览器后端默认 **Google Chrome + chrome-ego**（本机常驻小桥 $CHROME_EGO_HOME/src/daemon.mjs 连 Chrome 原生调试口 chrome://inspect/#remote-debugging），不再打开 ego-lite。每次重开整个 Chrome 后首次运行点 1 次「允许」；不关 Chrome 则后续 0 弹窗。设 BROWSER_BACKEND=ego 可秒回退旧 ego-browser。

## 0. 30 秒路由（先查这里）

| 现在要做什么 / 用户说 | 执行 | 只读这一个（主） | 需要时再补 |
|---|---|---|---|
| 新单 / 继续铺货 / 下一个 / 抓单报错 | `node puhuo.mjs grab` | references/runbook-grab.md | task-space.md |
| 判类目、标题、属性、尺码、route | 写 choices/decisions（fill 自动校验） | references/runbook-judge.md | attribute-rules.md / size-charts.md |
| 填表、上传、归档、断点续跑 | `node puhuo.mjs fill` | references/runbook-fill.md | skc-images.md |
| 单字段返修（领型/门襟/细节等） | `node puhuo.mjs repair --fix=attr:<字段>` | references/repair-mode.md | attribute-rules.md |
| 删除草稿 / 跳过商品 | `engine/_grab/delete_from_list.mjs`（DELETE_OFFER=...） | references/delete-draft.md | task-space.md |
| 空间找不到 / SPACE_NOT_FOUND / 无编辑页 tab / Chrome 调试连接失败 | 不新建空间，先查空间与 chrome-ego doctor | references/task-space.md | params-codes.md §7 |
| 改色 / 变种 / 颜色顺序漂移 | 先看处置步骤 | references/variant-colors.md | skc-images.md |
| 官方色图 / SKC 上传失败 / count 不对 | 先看最小处理 | references/skc-images.md | runbook-fill.md |
| 在线表 / AirScript / 换表 / 提交前审核 | 分别看对应文档 | references/kdocs-api.md 或 references/audit-script.md | params-codes.md |
| 字段、错误码、重量、核价、历史坑 | 先查速查 | references/params-codes.md | runbook-fill.md |
| 找脚本职责 / 入口 / 产出 | 直接查脚本清单 | references/scripts.md | — |
| 修改 choices/order/decisions 字段 | 先查数据层 | references/data-layer.md | params-codes.md |
| 追溯 2026-11-30 重构历史 | 仅历史回溯 | references/refactor-20261130.md | — |

**路由规则**：每次只读“主”那一份；跨任务先读主任务文档，再补一个共享约束（task-space 或 params-codes）。不要一次读多个无关 reference。**不在表内**：先用 `references/scripts.md` 定位脚本，再读对应文档；仍无法匹配就停下问用户，不要通读整个 references。

## 1. 每单硬边界

- 只写 <你的店铺名>；只做 S–2XL 标码；编辑页绝不刷新；未授权不保存、不发布；agent 止于「上传硬校验通过 + 已归档」。
- 文件读写走 OPS API；run_code 内禁 require / node:fs；shell 用 pwsh；长任务走后端 job + job_output(wait)，timeout ≥600000；**禁止前台 120s 跑 fill**。
- 单进程：同一单同一时刻只跑一个 fill；绝不并发，绝不 job_kill 后立刻重跑；只认 job status=completed 再判结果。
- 空间：grab / fill 启动先 resolveSpace → 只认 `PUHUO_SPACE_ID` / 浏览器脚本内 `globalThis.__PSID`；工作区是 Chrome 专属独立窗口，不读旧 cfg.spaceId、不回退 `spaces[0]`、不接管用户自己的窗口/「Space」；找不到即停。

## 2. 一单标准主线（只记这 4 步）

1. **grab**：`node puhuo.mjs grab` → 成功输出 `GRAB_OK`；只读 `_brief.md`（`_recon_out.json` 自动进 `_work/<offer>/`，fill 自动 hydrate，agent 不要主动读它）。
2. **判断**：读主图/尺码表，写根 `choices.json`（带 `_forOffer`）和 `product_<offer>/collected/decisions.json`；`fill` 会自动跑 judge 校验，不需要单独执行 judge 命令。5 项与判定见 `references/runbook-judge.md`。
3. **fill**：`node puhuo.mjs fill` → 自动 hydrate `_work/<offer>` 并完成链路、核价、上传、归档，见 `references/runbook-fill.md`。
4. **交付**：上传硬校验通过 + 已归档即停；保存与发布由用户做。

## 3. 关键决策（不看长篇也能判）

- **类目（先判定卡、后查id）**：采集类目不可信。① 只读【主图+1688属性】先得出「品类词/件数(单件|两件套)/帽型(连帽|无帽)/领型/袖长/版型」；② 再查 catId。**`公司类目映射_参考.csv` 仅用于查id/核对，禁止当判定依据、更别照候选直接选**（旧"卫衣一律推29018"会带偏：无帽/V领/半拉链/立领卫衣→29062）。选完由 judge 按 `资料/配置/precheck_rules.json` 的 catGates **写前阻断**（如 29018必须连帽证据、套装29046双表、单件单表、40469需衣长）。判不出→CAT_UNKNOWN→`route=skip`、设置`skipOffers`、关tab、**不删草稿**。
- **尺码**：先看 `sz_candidates.py` 的 `tableFound`；false → 用 `grab_1688_detail.mjs` 自采 + 联系表逐张复看；两轮都没有才算整表缺失 → `route=skip`、skipOffers、**删草稿**。只有整表存在、个别必填列缺，才派生并标注「估算」。
- **route**：single 单品；set 干净两件套（29046，两套尺码表，整套重量）；set_single_piece 脏套装只上单件（去颜色件数后缀、单件克重、只一套尺码表、必须给 choices.weight）；skip 太脏/整表尺码缺失/类目判不出。
- **重量**：详情尺码图分码重量取最大码 → 商品属性 → 颜色选项「重量Sxxx-XXLxxx」最大码 → 包装/件重尺；冲突高阶覆盖。
- **取图（默认模特图路）**：C 列主图固定 `ali.gallery[0]`；SKC 走**详情图模特图**——做带文件名联系表逐张看图定色，每色优先 3 张不同、实在没有就同 1 张复制 3 张，**禁中文水印图**，写 `picks_source.json`；**某色详情无模特图 → 用该色 1688 官方色图×3 补齐(A策略)**；**不同色源图 md5 不可相同**（官方图撞图则剔除该色，或对平铺图左右裁半得两张不同图）。

## 4. 常见卡住先看哪里

| 现象 | 先读 |
|---|---|
| `NO_ORDER` / `SPACE_NOT_FOUND` / 无编辑页 tab | references/task-space.md + params-codes §7 |
| `grab exit2/3/4/5`、MOQ_SKIP、跳过 | references/runbook-grab.md |
| `judge 缺项` / `attr.X 不在选项` | references/runbook-judge.md + attribute-rules.md |
| 尺码表找不到 / 整表缺失 / 必填列空 | references/size-charts.md + runbook-judge.md |
| 上传 count 不对 / 网络异常 / 重复上传 | references/skc-images.md |
| `_run_report` / 断点续跑 | references/runbook-fill.md（--from/--only） |
| 在线表 / 核价 / 错误码 | references/params-codes.md 或 kdocs-api.md |

## 5. 交付闸门（一句话版）

每色 3 张图、all=true、无 alicdn 占位；归档目录 `_archive/_arch_<offer>/` 存在；根目录无 `product_<offer>` 副本；未保存未发布。跳过单必须写清 skipOffers、是否删草稿、扫描/自采证据；估算列必须写口径。

## 6. 参考文档范围（只读命中）

- `runbook-grab.md`：抓单命令/流程/闸门/退出码；`runbook-judge.md`：判 5 项/两个文件/类目与尺码；`runbook-fill.md`：fill 链路/核价/上传/归档/续跑。
- `task-space.md`：空间解析、固定、重试边界；`attribute-rules.md`：属性值/克重/主图依据；`size-charts.md`：整表缺失/必填列/套装双表。
- `skc-images.md`：官方色图/裁剪/上传/失败重传；`variant-colors.md`：改色/变种/颜色错位；`params-codes.md`：字段/错误码/重量/核价/坑。
- `data-layer.md`：choices/order/decisions 字段；`scripts.md`：脚本职责；`delete-draft.md`：删草稿；`repair-mode.md`：单字段返修。
- `audit-script.md`：提交前审核；`kdocs-api.md`：AirScript/换表；`refactor-20261130.md`：历史，不建议用于当前执行。
- **规则/映射**：类目硬门+属性提醒=`资料/配置/precheck_rules.json`（judge 写前阻断；已合并原 attr_rules.json/cat_rules.json）；品类→类目参考=`资料/类目指引/公司类目映射_参考.csv`（**仅参考/查id**，非判据）。
