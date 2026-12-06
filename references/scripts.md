# 脚本清单与职责（参考）

> 执行流程看 `runbook-grab.md` / `runbook-judge.md` / `runbook-fill.md`；本文件只查脚本职责、入口、产出。

工作目录：$PUHUO_HOME。入口唯一：puhuo.mjs（实际编排在 stages/）。
浏览器后端默认：Google Chrome + chrome-ego（工具目录 `$CHROME_EGO_HOME/`，全局命令 `chrome-ego`）；`BROWSER_BACKEND=ego` 可秒回退旧 ego-browser。

## 入口与编排
- puhuo.mjs —— CLI 入口，转发到 stages/grab|judge|fill。
- stages/grab.mjs —— 抓单编排：resolveSpace() → runEgo(grab_all.mjs) 一进程跑 开单→recon→brief → 闸门（验证码/起批/预检）。
- stages/judge.mjs —— 判类目/校验：读 _recon_out.json 的 offer；首次自动铺填空纸（build_choices），之后校验 choices/decisions 5 项。
- stages/fill.mjs —— 填单编排：resolveSpace() → new_order --commit → 空间预检 _space_preflight → runNode(run_order.mjs) → 成功后 tidyRoot 归档。
- stages/_grab_browser.mjs ——（待补充：旧/备用抓单入口，当前主链走 grab.mjs）。

## lib/（框架）
- lib/ego.mjs —— 调浏览器后端的唯一出口：默认用 chrome-ego 运行 `node $CHROME_EGO_HOME/bin/chrome-ego.mjs nodejs ...`（spawnSync 直传参、继承 env），runNode（起 node 子进程，继承 env）、runPy、lastJSON、B/EGO/PY；`BROWSER_BACKEND=ego` 回退旧 ego-browser。
- lib/space-resolver.mjs —— resolveSpace()：按名字「铺货工作区」解析/新建唯一窗口，写 process.env.PUHUO_SPACE_ID + 资料/配置/space_state.json（不落 _tmp）。
- lib/space.mjs —— pickTask/pickEditPage/ensureListPage/ensureSpace：按 __PSID 取空间/编辑页；ensureListPage 在已有标签时新开标签、空空间用 p1。
- lib/gate.mjs / lib/gates.mjs —— 判类目/颜色/店铺等硬闸门断言。
- lib/store.mjs —— 每单目录与归档（tidyRoot）。

## chrome-ego 工具目录（$CHROME_EGO_HOME/）
- bin/chrome-ego.mjs —— 全局 CLI：`chrome-ego nodejs -e <code> | nodejs <file.mjs> | daemon <status|start|stop> | spaces | doctor`。
- src/daemon.mjs —— 常驻小桥：连接 Chrome 原生远程调试口，用 browser.bind() 复用单连接，避免反复弹「允许」。
- src/spaces.mjs / src/ego-runtime.mjs —— 将 TaskSpace 映射为 Chrome 专属 windowId；状态持久化；新标签走窗口内 anchor `window.open`。
- src/page-adapter.mjs —— ego-browser API 兼容层：listTaskSpaces/taskSpace/task.page/adopt/cdp/events/fetch/setInputFiles/popup/snapshot/waitForEvent 等。
- test/selftest.mjs —— 兼容层回归自检。

## engine/_grab/（抓）
- open_from_list.mjs —— 从产品管理草稿列表点开本单：点「编辑」得 editId、点「1688」开详情页；写 order.json 骨架；只用注入的 __PSID 空间，找不到即退出。
- tpl_recon.mjs —— 1688 取证：价/运费/克重/货号/供应商/颜色/尺码/属性/主图/内嵌色图；写 _recon_out.json；读者校验 1688 页 url 含本单 offer。
- grab_1688_detail.mjs —— 详情图按区域容器 module-od-product-description 取图（递归 shadowRoot），落 _tmp/<offer>/detail。
- recon_parse.mjs —— recon 解析辅助（HTML/字段清洗）。
- parse_offer_html.mjs —— 解析 1688 详情 HTML。
- brief.mjs —— 生成 _brief.md（取证摘要 + 候选类目 + 尺码表候选图 + 主图URL）。
- delete_from_list.mjs —— 从店小秘删除商品（起批量>1 等跳过用）；空间取 PUHUO_SPACE_ID/__PSID，删后刷新回读；操作见 references/delete-draft.md。

## engine/_fill/（填）
- run_order.mjs —— 全链编排（纯 Node）：setcfg→attr→sku_color→fill_all→defaults→crop→upload→(audit)→archive；本地算 G；--from/--only 续跑；SPACE_ID=PUHUO_SPACE_ID。
- _space_preflight.mjs —— 空间预检：只查 PUHUO_SPACE_ID/__PSID 指向个工作区的编辑页 tab。
- new_order.mjs —— 由 choices/decisions 生成 order.json；定位/追加在线表行；SKU 台账。
- setcfg.mjs —— 再生所有 *_config.json / 模板 EDIT_ID / 尺码表 CONFIG（续跑前必跑）。
- cat_pick.mjs / attr_fetch.mjs / attr_fill.mjs —— 判类目落地(cat_pick 切类目+回读) / 拉属性候选 / 按计划填属性。
- fill_all.mjs —— 标题、SKU、价格/重量、变种等批量填。
- tpl_defaults.mjs —— 属性/尺码等默认兜底。
- sku_color_images.mjs —— 官方色图：按 ali.colorAttr 名配内嵌色图下载（纯 node），落 collected/skcolor + picks.json。
- tpl_fix_colors.mjs / tpl_del_color.mjs —— 改色/删色重建变体。
- tpl_batch_variants.mjs —— 变种批量填（价/重等）。
- tpl_fill_titles.mjs —— 标题写入两处标题框（titles_config.json）。
- tpl_fixG.mjs / tpl_row_formulas.mjs —— 在线表 G 与 M:P 公式。
- tpl_size_charts.mjs —— 尺码表（上衣/下装两表）。
- tpl_sku_generate.mjs —— SKU 生成。
- tpl_upload_skc_images.mjs —— SKC 按颜色名上传（页面每行真实色名→color_order 序号→by_color_34/c{idx}_*.jpg）。
- tpl_verify_skc_proof.mjs —— SKC 上传回读校验（每色 count）。
- prep.mjs —— 采集图预处理（默认跳过，需要时 --prep）。
- puhuo_run.mjs / puhuo_one.mjs —— 在线表填表（kdocs AirScript，按 offer 防重）。
- audit.mjs —— 复核（默认跳过；加 --audit 才跑）。

## engine/ 其它
- engine/group_run.mjs —— 把多个 step 塞进一个浏览器脚本进程顺序跑（--fast 用；沿用 __PSID）。
- engine/kdocs_api.mjs —— 在线表 AirScript 读写（getRange/setRange/readRow/writeRow/findAppendRow/insertImage 等）。
- engine/_selftest_fix.mjs / engine/tpl_selftest.mjs —— 改动后自检（须 pass）。
- engine/close_order_tabs.mjs —— 跳过/异常时关标签。
- engine/_space/space_resolve.mjs —— 浏览器脚本内按名字解析/新建「铺货工作区」，输出 {ok,id,name}。

## 备注
- 本清单为“当前主链使用”的脚本；备份（*.bak_*）与 _deprecated/、references/_old/ 不属运行链。项目内 *.bak_* 备份已集中到 `$PUHUO_HOME/_backups/bak_20261202/`（2026-12-02 整理）。
- 若某入口不确定，已在相应条目标（待补充：…），以实际 puhuo.mjs/stages 调用为准。
