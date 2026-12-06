# judge 执行手册

> 只在“判类目/标题/属性/尺码/route”时读；抓单或填表不要读本文件。

## 命令与两个必写文件
- `node puhuo.mjs judge <catId>`
- 根 `choices.json`：必须带 `_forOffer`（=本单 offer）。
- `product_<offer>/collected/decisions.json`：判断凭证，尤其 category.mainImageRead/mainImageDesc。
- 缺 decisions 或 `_forOffer` 不符，judge 会当首次并重建/清空 choices。

## 判 5 项
1. **类目（先判定卡、后查id）**：采集类目不可信，禁止沿用店小秘采集类目/标题词。① 先读主图原图写 mainImageDesc，并先自答判定卡「品类词/件数(单件|两件套)/帽型(连帽|无帽)/领型/袖长/版型」；② 再拿它查 catId。**`资料/类目指引/公司类目映射_参考.csv` 只用于查id/核对，禁止当判定依据、别照候选直接选**（旧"卫衣一律推29018"是坑：无帽/V领/半拉链/立领卫衣→29062）。选完 judge 按 `资料/配置/precheck_rules.json` 的 catGates **写前阻断**（29018须连帽证据/套装29046双表/单件单表/40469需衣长/29047需胸围衣长或腰臀裙长/29050需腰围/长裤需腰围裤长）。判不出→CAT_UNKNOWN：route=skip、skipOffers、关tab、**不删草稿**。全量类目查 `资料/类目指引/类目索引_标码.csv`。
2. **标题**：130–200 字符；Womens + 场景词 Commute/Beach/Vacation/Daily/Casual/Wear + 节日词 Thanksgiving/Christmas + 品类词 Top/Set/Outfit/Pants/Dress/Shirt/Skirt + 季节词；无颜色词、无连字符。
3. **属性**：按 1688 属性+主图判；值必须在 `资料/属性模板缓存/<catId>.json` 的合法 options 内；类目预设 `属性预设_<catId>.json` 的 fixed 照填、variable 用本单值、skipDefault 不动。详见 `attribute-rules.md`。
   - **细节/领型必须逐件看主图核实真实部件（拉链/抽绳/口袋/纽扣/罗纹/不对称… 与 连帽/圆领/小立领/翻领…），禁止按款式关键词或类目预设套默认**（卫裤≠抽绳、开衫≠拉链）；单值控件取图上最显著的真实部件，图上确实没有就选「无」。没看清就再看主图/放大，不许凭关键词填。
   - **脚本强制**：若所选「细节/领型/门襟/门襟类型/图案/廓形/袖长」等**图上部件类属性**在 1688 属性/标题里找不到依据，必须先写 `product_<offer>/collected/detail_check.json`（`_meta.verifiedBy="agent-vision"`、`observed` 数组含所选值，如 {"拉链","口袋"}），否则 judge 的 `engine/_judge/detail_guard.mjs` 会直接拦截。
4. **尺码**：先找整张尺码表；`sz_candidates.py` 的 `tableFound=false` → `grab_1688_detail.mjs` 自采 + 联系表逐张复看；两轮无表→route=skip、skipOffers、删草稿。只有整表存在但个别必填列缺→派生并标「估算」。详见 `size-charts.md`。
5. **认色/route/取图**：route 必填 single|set|set_single_piece|skip；改色单按真实颜色配图。**默认模特图路**：做带文件名联系表逐张看图定色，每色优先3张不同、否则同1张×3，禁中文水印图，写 `picks_source.json`（_meta.verifiedBy=agent-vision）；**某色无模特图→该色1688官方色图×3(A策略)**；**不同色源图md5不可同**（官方撞图→剔除该色或平铺图左右裁半）。

## 快速查询
- `node engine/_judge/cat_lookup.mjs <catId>`：同时看属性必填项/选项数 + 尺码表套数/分类/必填/可选列。
- 属性映射校验：`node engine/_judge/validate_attr_map.mjs`（返回 PASS 才能改映射）。

## 开工数据体检（2026-12-03）
- 写 choices/decisions 前一次性核对：①颜色是否都有英文译名（缺则先在 资料/知识库/编码知识库.csv「颜色译名」补齐）；②供应商是否已在「供应商前缀」登记（judge 会 warn，缺则补前缀）；③套装必须两套尺码表 charts（第一套女上装、第二套女下装）；④decisions 必填 mainImageRead / mainImageDesc(≥6字) / action / targetCatId / targetBreadcrumb / reason——写了 mainImageDesc 时 judge 会自动补 mainImageRead=true。

## 通过标准
- 同命令第二遍出现「判断齐全」才可 fill。
- 缺项：按提示补齐；属性非法：改合法值或停下问，不硬填；尺码/类目 skip 要写清属于哪条路径。

## 相关
- 字段值/预设：`attribute-rules.md`；尺码表：`size-charts.md`；颜色变种：`variant-colors.md`；choices 字段：`data-layer.md`。

## 改判类目 / 返修类目（唯一正确路径，2026-12-04 实战）
改类目**不要在 order.json 里手改**（会白改：setcfg 读 choices、judge 读 decisions，两处不同步就反复失败）。顺序：
① 改根 `choices.json` 的 `attr.catId / className / chartValues / attr.presetVars`；
② 改 `product_<offer>/collected/decisions.json` 的 `category.targetCatId / targetBreadcrumb / reason`；
③ 直接 `node puhuo.mjs fill`（fill 内 new_order 会按 choices 重建 order.json）。
已归档单改判：先从 `_archive/_arch_<offer>/` 把 `product_<offer>` 和 `_work/<offer>/*.json` 拷回根，再走①②③；fill 发现在线表已有该 offer 会复用旧行、不重复写行。
