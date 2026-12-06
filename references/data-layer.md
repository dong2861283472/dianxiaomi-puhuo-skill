# 数据层：零代码换单（new_order / run_order）

> 目标：换单**只填数据、不改任何 `.mjs`**。每单只产生一个 `choices.json`（+ 改色单的 `picks.json`）。
> 目录 `$PUHUO_HOME`。浏览器脚本用 `chrome-ego nodejs -e "await import('file:///$PUHUO_HOME/<脚本>.mjs')"`；纯 Node 脚本用 `node xxx.mjs`。如设 `BROWSER_BACKEND=ego` 则回退旧 `ego-browser`。

## 每单 5 步

1. **开单**：`engine/_grab/open_from_list.mjs` 从列表页开单，写出带 `shop`/`shopVerified` 的 `order.json` 骨架（详见 `references/task-space.md`）。
2. **读真值**：`engine/_grab/tpl_recon.mjs` → `_recon_out.json`（1688 价格/运费/克重/颜色/货号/供应商 + 店小秘当前颜色/尺码/类目段 `catSeg`）。
3. **写凭证 + 数据**：`engine/_judge/gate_init.mjs` 生成 `collected/decisions.json` 并填 `category` 段；`cp choices.template.json choices.json` 填人工项；`node engine/_fill/new_order.mjs --commit` 生成 `order.json`（并推进 `资料/知识库/sku_seq.json`）。
4. **预检**：`node engine/_fill/run_order.mjs --dry`（只打印缺项与步骤，不连浏览器）。
5. **一条命令跑完**：`node engine/_fill/run_order.mjs --archive`。

内部顺序：`tpl_recon(一次取全) → grab_1688_detail(抓详情图,失败不中断) → puhuo_run(消费 recon 注入的真值) → tpl_row_formulas(复制上一行 M:P) → tpl_fixG(回填 row/核价G) → setcfg → [噪音伪色→tpl_del_color 只删行 / 真改色→tpl_fix_colors] → prep → sku_color(无 picks 时抓官方色图) → attr(默认开) → fill_all → tpl_defaults → tpl_crop_skc.py → tpl_upload_skc_images → audit → archive(当 allPass 且 --archive)`。

## choices.json（唯一每单要填的数据文件）

由 `choices.template.json` 复制。字段：

| 字段 | 必填 | 说明 |
|---|---|---|
| `title` | 是 | 英文标题（temu 规则生成，≤200 字符、无颜色词/连字符、含 W46 词）；先 `$T.Length` 校验 |
| `cnName` | 是 | 中文品名（预检要求，仅作类目判断兜底，不写入店小秘） |
| `chartValues` | 是 | 尺码表数值 `{ "参数": [每码一值...] }`；键按类目常用列（女上装 胸围/衣长/袖长；女下装 腰围/臀围/裤长/裤内长；文胸 下胸围/杯高） |
| `sizes` | 是 | **商家实际码，必须人工核对**：以 `ali.sizeAttr` 为准，页面预置码不符时显式写；不填会退回 `dx.sizes`（可能是错的预置码） |
| `colors` | 改色单 | 真实颜色数组，顺序=最终颜色顺序；不填则用 `ali.colorAttr`，再退 `dx.colors` |
| `seq` | 否 | **不要预填**！留空由 `资料/知识库/sku_seq.json` 台账自动取下一号；只有特意指定序号时才手填（填错会重号并带偏台账） |
| `weight` | 否 | 缺省取 `ali.weight`（件重尺最大克重） |
| `className` | 否 | 尺码分类；缺省由 `catSeg` 粗判（套装识别为 `__套装__` 并 warning） |
| `tplName` / `outDir` / `pullDir` | 否 | 缺省自动：`<货号>-<品类>` / `product_<offer>` / `product_pull_<editId>` |
| `attr` | `--attr` 单 | 见下 |
| `picks.json` | 改色单 | 另存 `<outDir>/collected/picks.json`，`{"颜色名":["图号",...]}`；官方色图方法由 `engine/_fill/sku_color_images.mjs` 自动写，一般不用手填；未改色单留空 |

### attr（默认 `--attr`）

- **最省事写法**：`attr:{catHint, applyCat:false, presetVars:{"织造方式":"梭织","领型":"连帽","季节":"春/秋","面料":"中弹","细节":"拉链"}}` —— run_order 读 `资料/属性模板/属性预设_<catId>.json` 的 fixed 加 presetVars 自动生成 items，排除默认不改项（里料纹理/面料纹理1/面料克重/基布成分/品牌名），自动补 audit 的 `expect.attrs`，保住 14/14。同类目只需给 5 个可变项，此时 `--dry` 提示「无 items」可忽略。
- **无预设的新类目**才手写 `attr.items:[{name,value}]`：`name` 必须是当前 catId 模板里 required 且折叠可见的真实属性名，`value` 必须是其 options 里的合法值（禁止自造/近义名）。
- 不想填属性：`node engine/_fill/run_order.mjs --no-attr`，audit 退化为 13/13。
- `applyCat` 与 decisions.json 的 `category.action` 必须一致（switch↔true、keep↔false）。

## engine/_fill/new_order.mjs

- 输入：`_recon_out.json` + `资料/知识库/编码知识库.csv` + `资料/知识库/尺码分类知识库.csv` + 可选 `choices.json`。
- 输出：`--commit` 写 `order.json`（并 `资料/知识库/sku_seq.json` 该前缀 = seq）；否则草稿写 `orders/<offer>.json`。
- 参数：`--commit` 正式写入；`--recon=<path>` 指定 recon 输入；`--out=<path>` 指定输出。
- 自动生成：`sku = 前缀+序号-货号`（前缀查 `资料/知识库/编码知识库.csv`「供应商前缀」，货号内 `-` 先删）；`colorMap` 查「颜色译名」（缺译名 warning）；`sizes/weight/outDir/pullDir/expect(40×30×2/99/USD/500/1)`；透传 `order.json` 已有的 `shop/shopVerified`。
- warning 处理：缺颜色译名→补 CSV 再重跑；供应商无前缀→加 CSV 行或 `choices.prefix`；序号未定→补 `资料/知识库/sku_seq.json`；缺 title/cnName/chartValues→补 choices.json；`__套装__`→需两套尺码表（见「套装」）。

## engine/_fill/run_order.mjs

- 纯 Node 编排器，逐步用子进程跑各 `.mjs`，从各步 `_*_out.json` 回填 `order.json`（row、核价 G、重量）。
- 步骤常量：`recon, puhuo, fixG, setcfg, color, prep, attr, fill_all, defaults, crop, upload, audit`（另有 recon 后的 grab_detail、fixG 前的 row_formulas、prep 后的 sku_color 三个子步）。
- 参数：默认正式执行；`--dry` 只打印；`--archive` 通过 audit 后归档 `product_<offer>` / `product_pull_<editId>` / `_tmp/<offer>` 到 `_archive/_arch_<offer>/`；`--from=<step>` / `--only=a,b,c` 断点续跑；`--order=<path>`；`--no-attr`。
- 环境变量：`BROWSER_BACKEND`（默认 `chrome`，设 `ego` 秒回退旧 `ego-browser`）、`EGO_BIN`、`PY_BIN`、`NODE_BIN`、`PUHUO_SPACE_ID`、`PUHUO_SKIP_SHOP_GATE`（仅人工确认时跳过店铺闸门）。
- 预检缺字段（offer/editId/title/cnName/colorMap/chartValues/weight）直接退出。
- 颜色：比对 `order.colorMap` 键 与 `dx.colors`（页面真实色序，含伪色）：只比目标多出伪色→`tpl_del_color` 只删行；真缺色/换色→`tpl_fix_colors` 重建；完全一致→写新鲜 `color_order.json`。
- SKC：crop 前若 `<outDir>/collected/picks.json` 不存在，best-effort 跑 `engine/_fill/sku_color_images.mjs` 抓 1688 官方色图写 picks（改色单手工 picks 不被覆盖）。
- 产出 `_run_report.json`（每步 ok/耗时/结果）；`process.exit(allPass?0:2)`。

## 判断凭证 decisions.json

`product_<offer>/collected/decisions.json`，`engine/_judge/gate_init.mjs` 生成骨架。`category` 段供 `assertCategoryGate` 校验（结构见 `references/task-space.md` 与 `lib/gate.mjs`）。SKC 选图闸门已关闭，不需要 `colors` 段。

## 两个词典（只加数据行，不改代码）

- `资料/知识库/编码知识库.csv`（表头 `类型,项目,内容/值,备注`）：
  - `供应商前缀` 行：`项目`=1688 供应商全称，`内容/值`=前缀（如 `广州市泽创服饰有限公司,GZZC`）。
  - `颜色译名` 行：`项目`=中文色名，`内容/值`=英文（如 `高级黑,Premium Black`）。「高级黑/黑色」要分开译以免 SKU 重号。
  - 还有 `SKU规则` 行（说明用）。
- `资料/知识库/尺码分类知识库.csv`（表头 `尺码分类,默认尺码,该类目可用参数列,常用填写列,实测/经验备注`）：`new_order` 用 `常用填写列` 提示 chartValues 该填哪些键；`tpl_size_charts` 按弹窗表头关键字自动勾选。

## 资料/知识库/sku_seq.json（序号台账）

- 形如 `{"GZZC": 53, "GZYEL": 92}`：每个前缀当前已用到的最新序号。
- `new_order --commit` 时把该前缀推进到本次 `seq`（`choices.seq` 优先，否则 `台账值+1`）；同一单重复 commit 幂等不跳号。
- 手工做法：新前缀先在此登记当前最大值；`choices.seq` 可显式指定序号。

## 套装 / 连体（两套尺码表）

- `new_order` 若把 `catSeg` 判为套装会 warning，`className` 落为 `女上装`、`chartValues` 只是单套。
- 两套尺码表用 `order.json` 的 `charts` 数组（每套 `rowLabel/tplName/className/values`），`engine/_fill/setcfg.mjs` 把 `charts` 写成 `engine/_fill/tpl_size_charts.mjs` 的 `CHARTS`（多套）；`engine/_fill/tpl_size_charts.mjs` 按每套 `className` 自动选「尺码分类」。
- **`engine/_fill/new_order.mjs` 不会把 `choices.charts` 复制进 `order.json`**：套装必须在 `new_order --commit` 之后手工把 `charts` 写进 `order.json`。
- 经验：套装默认第一套「女上装」、第二套「女下装」。商家只给上装数据时，下装按合理经验分码（腰围/臀围/裤长/裤内长，裤内长=裤长−20），交付卡注明估算。

## order.json 是「当前单」共享文件

同一时刻只允许一个流程操作：`run_order` 运行期间不要另起 `new_order --commit`（会串单/覆盖）。

**override 落点**：`order.puhuo` 由 run_order 每次运行整体重写（只保留 recon 注入的键），手工改会被冲掉；`puhuo_config.json` 也不要手改。人工兜底一律回填 `_recon_out.json` 的 `ali.*` 字段后重跑。run_order 支持的 puhuo 键共 8 个：`skuRawOverride`、`newPriceOverride`、`imgOverride`、`shipOverride`、`supplierOverride`、`prefixOverride`、`seqOverride`、`weightOverride`（由 recon `ali.skuRaw/price/img/ship/supplier/…` 注入，键名不是 selfShipOverride）。
