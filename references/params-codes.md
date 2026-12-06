# 参数、字段、错误码与踩坑（参考）

## 1. 配置文件与真值源
- 资料/配置/_open_from_list.json —— 开单配置：shop（必填 <你的店铺名>）、reverse、skipPaved、skipOffers（已跳过 offer 名单）。spaceId 字段已不用于选空间（空间由 resolveSpace 按名字解析）。
- 资料/配置/space_state.json —— 脚本自维护，记录当前「铺货工作区」{name,id}（运行时状态，非手工）。
- 资料/属性模板缓存/<catId>.json —— 该类目属性 + 每个属性全部合法选项。
- 资料/属性模板/属性预设_<catId>.json —— fixed / variable / skipDefault（照填、按单判断、默认不改）。
- 资料/知识库/尺码分类知识库.csv —— className→尺码列（女上装：胸围全围;衣长;袖长;肩宽;腰围全围；女下装：腰围全围;臀围全围;裤长;裤内长）。
- 资料/知识库/编码知识库.csv —— 「颜色译名」（中文→英文，无空格）与「供应商前缀」（供应商全名→前缀）。
- 资料/知识库/sku_seq.json —— SKU 序号台账。

## 2. choices.json（根目录，judge 读）关键字段
- route：single | set | set_single_piece | skip（必填）；skip 用于太脏/整表尺码缺失/类目判不出，必须同时处理 skipOffers；尺码缺失删草稿，类目缺失不删。
- title：130–200 字符英文；含 Womens + 场景词 + 节日词 + 品类词 + 季节词；无颜色词/连字符。
- cnName：中文品名。
- colors：[中文颜色]；sizes：[S/M/L/XL/XXL 交集]。
- className：女上装 / 女下装（决定尺码列）。
- weight：本单申报重量（kg→g 口径按尺码图/属性，见 §5）。
- chartValues：{列名: [每码数值]}；列名按 className 的尺码列。judge 校验每列长度= sizes 数。
- charts：套装两表 [{rowLabel:尺码表/尺码表2, tplName, className, values}]（set 用）。
- attr：{ catId, applyCat, targetBreadcrumb, presetVars:{属性名:值} }；值必须在候选合法选项内。
- imageRoute：{ mode: official | model }（默认 official）。
- _forOffer：必须= 本单 offer（否则 judge 视为首次重置）。

## 3. product_<offer>/collected/decisions.json（judge 读）
- offer；
- category：{ currentBreadcrumb, mainImageRead:true, mainImageDesc(≥6字，写品类/领型/袖长/门襟/厚薄/图案), from1688, action:"switch", targetCatId, targetBreadcrumb, reason }；
- colors：{}（普通）。

## 4. 类目判定（先判定卡、后查id；映射仅参考）
- **判定靠主图+1688属性**：先自答判定卡「品类词/件数/帽型/领型/袖长/版型」，再查 catId。`资料/类目指引/公司类目映射_参考.csv` 仅用于查id/核对、**非判据**（照它直接选=踩坑）。以下常见对应仅供查id：
  - **卫衣看帽**：连帽→**29018**；无帽/V领/半拉链/立领→**29062**（旧"卫衣=29018"会带偏无帽款）；运动上衣(长袖紧身/半拉链/立领压缩)→29062；运动T恤→29023；背心→29024；夹克→29041；Polo→29022。
  - 干净两件套→**29046**；连衣裙/裙裤→29047；紧身裤→29027；长裤→29030；卫裤→29031；短裤→29026；文胸→29033；瑜伽连体→40469。
- 颜色带件数后缀（（裤子）/（长裤）/（上衣）等）= 1688 拆卖脏套装，禁 set（route=set_single_piece 或 skip）。
- **采集类目不可信（2026-12-03）**：不得沿用店小秘采集类目或标题关键词直接定类；以主图+1688属性重判。**选完 judge 按 `资料/配置/precheck_rules.json` 的 catGates 写前阻断**（29018须连帽证据/套装29046双表/单件单表/40469需衣长/29047需胸围衣长或腰臀裙长）。判不出合法类目→CAT_UNKNOWN：route=skip、设置 skipOffers、关闭 tab，**不删草稿**。

## 5. 重量取值（高→低）
① 详情图识图（尺码图/成分图克重，逐单不同）；② 商品属性克重；③ 颜色选项噪声「重量Sxxx-XXLxxx」按最大码（recon_parse 解析进 ali.weight 并剔除该噪声色）；④ 包装信息/件重尺。
冲突高阶覆盖；套装整套重量、单件取该单件尺码图克重。

## 6. 核价公式（与在线表一致）
K=重量(第10列)，L=成本=1件起批价+运费(第11列)。
- M = K>=1000 ? K/1000*70+4 : K*0.07+4
- N = K<100→17, <200→17, <250→19, <300→21, <350→24, <400→26, <450→29, <500→31, <550→34, <600→36, <650→39, <700→41, <800→39, <900→51, 否则 56
- G = Math.round((L+M+N)/0.57)（毛利目标约 30–35%）

## 7. 错误码 / 闸门
| 现象 | 含义 | 处理 |
|---|---|---|
| grab exit2 noDraft | 无可用草稿 | 看 tried，补货/换店 |
| grab exit3 allSkipped | 全跳过 | 看 skipped 原因 |
| grab exit4 CAPTCHA | 1688 验证码 | 人工过验证后重跑 grab |
| grab exit5 MOQ_SKIP | 起批量>1 | 已删商品，下一单 |
| judge 缺项 / attr.X 不在选项 | 5项没填全 / 属性值非法 | 补齐 / 改合法值 |
| judge / 预检 CAT_UNKNOWN | 采集类目不可信或判不出合法类目 | route=skip、skipOffers、关 tab，不删草稿；不按经验硬判 |
| 尺码表整表缺失 | 扫描 + 自采后仍无真实表 | route=skip、skipOffers、删草稿；交付列证据 |
| SPACE_NOT_FOUND | 浏览器脚本按 __PSID 找不到空间（不回退） | 检查 resolveSpace / PUHUO_SPACE_ID / chrome-ego spaces |
| 空间预检失败：无编辑页tab | 固定工作区无本单 editId 编辑页 | 重抓（grab）；勿新建空间/勿动用户窗口 |
| DEVTOOLS_PORT_MISSING | Chrome 未开原生远程调试或 DevToolsActivePort 丢失 | 在 Chrome 打开 chrome://inspect/#remote-debugging 开启；chrome-ego doctor |
| ALLOW_TIMEOUT | Chrome 重开后首连等待点「允许」超时 | 在 Chrome 弹窗点一次「允许」后重试；不要反复弹脚本 |
| fill 某步失败 | 见 _run_report.json | --from / --only 续跑 |

## 8. 历史踩坑
- 旧 ego 导入脚本不继承环境变量（历史坑，chrome-ego 已正常继承 process.env）：兼容脚本仍用 runEgo 注入的 globalThis.__PSID 保持行为一致。
- 禁止 spaces[0] 静默回退：找不到空间即抛 SPACE_NOT_FOUND；Chrome 专属窗口被关掉时也显式失败，不接管用户日常窗口。
- 2026-12-05 浏览器后端切换：默认 Google Chrome + chrome-ego 常驻 daemon；runEgo 用 spawnSync 直传参并继承 env；`BROWSER_BACKEND=ego` 可秒回退旧 ego-browser。
- 预检不得遍历/接管其它空间：只查本单固定空间（否则会激活用户「Space」、挤掉本单编辑页标签）。
- 官方色图 URL 常为 ...jpg_sum.jpg，还原去 _sum 后若已带扩展名不要再补 .jpg。
- 上传按颜色名映射，不按行号；页面行序变化（改色单默认+自定义混排）也不串色。
- audit 默认跳过；核对以 upload all=true（每色3张）为准。
- 单进程：不并发 fill、不 kill 后立刻重跑；只认 job completed。
- 写表 setRange 只写 A{row}:L{row}，M:P 是公式列；整行复制用 copyEntireRow。
- **2026-12-03 runEgo/变种修复**：run_order 曾自己 spawnSync 拉 ego，Windows 偶发 `getOrCreateModuleJob`；已统一走 `lib/ego.runEgo`（shell+临时文件）。`applyCat=false + 手写 items` 路径会自动跑 `tpl_fix_colors` 重建变种，避免切类目后 `tpl_sku_generate` 空表。

## 8.1 领型/细节/门襟类型 判读与取值（2026-12-02 复盘补充）
- 主图必读：judge 前 read_image 主图原图，mainImageDesc 来自识图；禁止用标题/1688 属性拼接。
- 领型映射：立领 → 小立领；V领 → v领。29046 合法领型含「小立领」「v领」（注意没有单独的「立领」）。
- 29046 合法「细节」原文（部分）：拉链、抽绳、假抽绳、……、无。
- 29046「门襟类型」原文：套头衫、半开门襟、开门襟。
- 填写口径：前拉链款 细节=拉链、门襟类型=半开门襟；松紧抽绳短裤 细节=抽绳（单值控件取主视觉）。
- 一致性：以上均以 资料/属性模板缓存/29046.json 的 values 原文为准，不新增非法值。
- judge ⚠ 标记：套装/上装且 细节=无/空 或 领型=空 时输出「⚠ 漏填提醒」，不阻断。
- **数据化（长期）**：属性取值映射在 资料/属性模板/attr_value_map.json（generic+类目覆写）；**类目硬门(catGates)+属性提醒(attrWarnRules)统一在 资料/配置/precheck_rules.json**（原 attr_rules/cat_rules 已合并删除）；一致性用 engine/_judge/validate_attr_map.mjs 校验。

## 8.2 起批数量拦截口径（2026-12-02 改为固定字段）
- 取值：1688 详情内嵌 JSON 的 currentPrices.beginAmount 的**最小档**（固定字段，不再用正文正则）。实现：engine/_grab/parse_offer_html.mjs 输出 moq；tpl_recon 用它覆盖 ali.moq（moqSrc=currentPrices.beginAmount）。
- 判定（stages/grab.mjs）：moq==1 正常通过；moq!=1（2/3/…）→ 跳过并从店小秘删除该商品（level=MOQ_SKIP，exit 5）；moq 为空/无法解析 → 视为不确定，不拦截，但日志 ⚠ 标注复核（不确定点）。
- 历史坑：页面单位可能是「条/件」，旧正文正则只匹配「件起批」，导致「2条起批」漏拦截（本单 1003546143975 实锤）。已改固定字段。
- 待补充：若要求改为按 DOM 选择器直取，页面「起批」文本/价格块的具体选择器待补充；当前以 JSON 固定字段为准。
- 已修（2026-12-03）：engine/_grab/delete_from_list.mjs 空间改为 PUHUO_SPACE_ID/__PSID（不再读 _open_from_list.json.spaceId，不回退 spaces[0]）；删除点击改为可见 li 坐标点击，删后刷新列表按 offer href 回读核验。

## 8.2.1 重跑已归档旧单：必须先摆正根目录数据（2026-12-05 实测踩坑）
- 场景：已归档单要再跑一遍（验证/返修），从 `_archive/_arch_<offer>/` 取回 `_work/*.json`、`product_<offer>`、`_tmp/<offer>` 后直接 `node puhuo.mjs fill`。
- 坑：`stages/fill.mjs` 的 hydrate 逻辑是「根目录没有 order.json 时，用 `choices._forOffer`，否则用 `latestWorkOrder()`」。**若没把目标单的 `choices.json` 放回根目录**，就会按 `_work` 里最新的一单回灌 → 跑到别的单上去（本次实测跑到测量时抓的另一单，幸好空间预检按 editId 拦住了，未写表未填表）。
- 正确顺序：① 把 `_work/<offer>/choices.json` 复制到根 `choices.json`（确认 `_forOffer` = 目标单）；② 清掉根目录其它单遗留的 `order.json`/`_recon_out.json`/`_brief.md`；③ 确认目标单编辑页 tab 在（不在就先 goto 它的 `popTemu/edit?id=<editId>`）；④ 再 `node puhuo.mjs fill`。
- 附带副作用核对：误跑单若在 `new_order --commit` 阶段中止，`order.row` 为空 = 没写在线表；但 `资料/知识库/sku_seq.json` 的前缀序号会被白推一位，需手工退回（本次 SZYRL 12→11）。
- 幂等验证：同一单重跑，SKU 序号、在线表 row、核价 G 均应与首跑一致（本次 990164706448 两次都是 SZYRL11-TWY7004 / row 594 / G 236）。

## 8.3 在线表行号语义（2026-12-03）
- new_order / run_order 日志里的 `row(预计)=` 是预测追加行，**真实在线行以 kdocs 回读为准**；连续递增即正常，**不必逐单回读在线表**核对（避免误判撞行虚惊）。只有怀疑漏写/覆盖时才 readRow 核。
- 直跑 `run_order --from=… --archive` 收尾已自动 tidy（A1 修复），无需再手工搬 _work。

## 9. 文档与脚本差异（已知/待确认）
- 本文按本次重构后脚本行为撰写（resolveSpace / PUHUO_SPACE_ID / __PSID / 预检固定空间 / 删 spaces[0]）。
- （待补充：stages/_grab_browser.mjs、parse_offer_html.mjs、recon_parse.mjs 的具体调用关系如需写入）。
- 若发现文中口径与脚本不一致，以脚本为准，在此登记待确认，不擅自改脚本。
