# 变种颜色与商品实际不符的处置

> 事故背景见 `references/changelog.md`。

## 什么时候用

店小秘「变种信息」的颜色列与 1688 商品属性「颜色」不一致，典型是被采集成默认色：

- 默认色常见：白色、红色、黑色，以及米白、乳白、象牙白等近似白。
- 判据：1688 属性「颜色」列表（如 高级黑,徽章蓝,樱桃红,巧克力棕,落樱粉,酱紫色）必须逐个对上。
- 注意：SKU 列可能残留上一版正确颜色（如 高级黑-S），**不能据此认为颜色是对的**，以颜色列为准并重建。

## 处置步骤（变种属性）

1. 打开右侧导航 `a.anchor-menu-item` 文本「变种属性」（href 带 #skuAttrsInfo）；等 1s。
2. 颜色选项在 `#skuAttrsInfo` 内，结构是 `div.sku-option`（内含 `input[type=checkbox]` 与色名文本），**不是 label**。
3. 取消所有已选颜色（排除 S/M/L/XL 等尺码）：
   ```js
   const el=document.getElementById("skuAttrsInfo");
   [...el.querySelectorAll(".sku-option")].filter(o=>o.querySelector("input[type=checkbox]")?.checked && /色|红|蓝|黑|白|绿|紫|棕|粉|黄/.test(o.innerText)).forEach(o=>o.querySelector("input[type=checkbox]").click());
   ```
4. 添加自定义颜色（调色板没有的名字）：底部输入框 + 「添加」按钮。
   - **一次只加一个**；每次先把输入框值置空（原生 setter + input 事件），再输入名字，点「添加」，等 800–1000ms。
   - 连续快速加 6 个会只成功 1~3 个（实测），必须逐个加、逐个验证。
   - 验证：`#skuAttrsInfo .theme-value-text[title="颜色名"]` 存在。
5. 调色板没有且添加不进去的名字，用最接近的标准色并记录映射：
   - 高级黑 → 黑色；落樱粉 → 粉红色；深蓝/藏蓝 → 蓝色/藏青色；酒红 → 酒红色；燕麦 → 杏色/米白色。
   - 交付卡要写清「X→Y 映射」，不得假装是原名。
6. 勾选目标 6 色（每勾一个等 300–500ms），回读 `#skuDataInfo` 第一张可见表：
   - `colors` = 6 个目标色（顺序即 SKC 行序）
   - `rows` = 6 × 码数（如 24）
7. 颜色改动会重建全部变种行，**原有 SKU/申报价/重量/默认值全部清空**，必须重跑后续步：
   `node engine/_fill/run_order.mjs --from=color`（内部依次 fix_colors → fill_all（SKU/批量价重/尺码表/标题）→ defaults → crop → 官方色图/上传 → audit）。不要整链从 recon 重来。
8. SKC 行序以新颜色顺序为准，用 PIL 拼「行号→颜色名→采集图」联系表逐行目视核对后再传。

## 切类目重建后颜色顺序漂移 → SKC 全色错位（2026-12-01 已修脚本）
- 现象：改色一致、无改色动作的普通单，audit 15/15 但 SKC 图与颜色行**全部错位**（如乌梅紫行放黑色图）。
- 根因：`attr` 步切类目后重建变种，页面真实行序变成 `rb.table.order`；但 `run_order.mjs` 的 color 步「颜色一致」分支仍用 recon 的 `dxColors` 写 `color_order.json`，crop/upload 按旧顺序配图。
- 修复：`engine/_fill/run_order.mjs` 新增 `colorOrderAfterRebuild`，重建后记录 `rb.table.order`，color 步优先用它写 `color_order.json`，日志打「（用重建后真实顺序）」。返修若走 `--only=crop,upload,audit` 跳过 color 步，**必须手工确认 color_order.json 的 order = 页面实际行序**，否则照样错位。
- 验收：`node --check engine/_fill/run_order.mjs` + `node engine/tpl_selftest.mjs`（pass=5）；每色 SKC 首图与色名一致；audit 15/15。

## 官方色图无模特的特殊单 → 改取详情图模特图（2026-12-01）
- 判据：1688 官方色图是平铺无模特、用户明确要求不用时（如 1028769489978 速干T恤）。
- 做法：把详情图里竖版模特图（宽/高 0.6~0.85）筛出，做**带文件名标签的缩略图联系表**，一眼按颜色定位每色 3 张 → 复制到 `collected/models/<色>_1..3.jpg` → 改写 `collected/picks.json` 的引用为 `models/<色>_N.jpg` → `run_order.mjs --only=crop,upload,audit`。
- 禁止：先做全图大联系表再逐张读原图；用户口径是看缩略表快速定位即可，不必读尺码表那样细。

## 坑

- 颜色选项不是 label：按 label 找会只找到尺码，点不动。
- 双击颜色单元格会打开「引用采集图片」弹窗，不是改名入口；改名/加色只在「变种属性」做。
- 添加输入框必须每次清空，否则第二次会拼成「高级黑樱桃红」之类的脏名字。
- 添加失败不报错（按钮无反馈），只能靠 `.theme-value-text` 回读验证。
- 颜色重建会让已传的 SKC 全部清空，必须重传。
- 颜色名没进 COLOR_EN 时 SKU 会带中文（曾漏译巧克力棕/酱紫色）：setcfg 已改为回读 `skuMissing`，audit 已加「SKU 前缀=表格 sku 且无中文」检查，填完必须看到 14/14（`--no-attr` 时 13/13）。
- 交付时颜色名要与实际一致；用了调色板近似色必须写明映射。


## 自定义色残留 → 弹「已经存在相同的变种属性」+ 中文 SKU（脚本已修复）
- 现象：改色后颜色变多（如 7 色×4=28 行）或某色 SKU 变中文；店小秘添加时弹「已经存在相同的变种属性」。
- 根因：`engine/_fill/tpl_fix_colors.mjs` 旧版第一步只「取消调色板里勾选的颜色」，**没删除已存在的自定义色条目**（自定义色是 `.theme-value-edit` chip，不是调色板 .sku-option）。残留系统自带色（如 `树莓红【NEW】新颜色`）留下，再次添加同色被忽略；该残留色名不在颜色英译表 → SKU 回退中文。
- 修复（已写入 engine/_fill/tpl_fix_colors.mjs）：
  - 新增 1b 步：取消「不在目标集合里的已存在自定义色」——找该色名 chip 内的 `input[type=checkbox]` 并 click（自定义 chip 也带 checkbox，可用「元素向上找 6 层内 input[type=checkbox]」定位）。
  - 第 2 步：目标色若已在表里（`tableInfo().order` 含）则跳过，不重复添加，避免弹窗。
- 自检：改色后回读 `#skuDataInfo`，`colors` 必须**恰好等于**目标颜色集合、`rows`=色数×码数；audit 14/14（`--no-attr` 时 13/13，含「SKU 前缀=表格 sku 且无中文」）。
## 改色单配套：decisions 类目门禁 + 套装双表 + 重做旧单（2026-11-30 家机实单 1007409336041）
- 改色走 run_order 的 color 步（真改色→tpl_fix_colors 重建变种）。attr 步之前会撞 assertCategoryGate / assertCategoryMatch，读 product_<offer>/collected/decisions.json 的 category 段。
- 坑1(类目门禁)：decisions.category.targetCatId 若是旧值(如 29062 运动上衣)而实际 29046 套装 → 抛「实际29046≠target29062」→ attr 步中止 → 属性(如成分)漏填 → audit 14/15 fail。修：把 decisions.category 改成正确决定。只想补属性、不想切类目时：decisions.category.action=keep(currentBreadcrumb 写当前路径) + order.attr.applyCat=false + 给一个 items 占位触发「直接按 items 填」分支(跳过 cat_pick、避免切类目重置颜色)，再 --only=attr,audit --archive。
- 坑2(套装)：29046 是两套尺码表，order.json.charts 两套(上装/下装)，new_order 不生成须手写注入(order.json 加 charts 数组)。
- 坑3(重做旧单)：表格已有旧行时 run_order 会复用旧行并跳过填表，fixG 用旧行重算可能失败。正解：沿用旧行、order.price 取旧行 G(如418)、sku/seq 还原成旧行的(如 GZQS31/31，别让 new_order 推到 32)，再 node engine/_fill/run_order.mjs --from=setcfg --archive 只做编辑页；属性/审核用 --only=attr,audit --archive。
- 坑4(成分)：成分必填(含百分比，本流程填100%)，值取该类目预设的合法值。

