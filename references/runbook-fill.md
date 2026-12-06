# fill 执行手册

> 只在“填表/上传/归档/断点续跑”时读；判类目或抓单不要读本文件。

## 命令
`node puhuo.mjs fill [--image-route=official|model] [--from=<步>] [--only=<步>]`
- 默认 image-route=official（官方色图）；model 仅在用户明确要求详情图识图时用。
- 单进程、只认 job completed；禁止并发、禁止 job_kill 后立刻重跑。
- `fill` 启动自动 hydrate `_work/<offer>/`，并自动跑 judge 校验；正常只需 `puhuo grab` → `puhuo fill` 两条命令。

## 主链
`new_order --commit`（建 order/定位或追加表行）→ `_space_preflight`（固定空间本单 editId 编辑页 tab）→ `run_order`：
setcfg → attr（预设生成 items + attr_fill 已填即跳过）→ sku_color（官方色图，纯 node）→ fill_all（标题/SKU/价重/变种）→ defaults → crop → upload → 本地算 G 与在线表并行 → 归档。

## 核价（本地预算，不等在线表）
- K = 重量 = 表格第 10 列；L = 成本 = 1 件起批价 + 运费 = 第 11 列。
- M = K>=1000 ? K/1000*70+4 : K*0.07+4。
- N：K<100→17，<200→17，<250→19，<300→21，<350→24，<400→26，<450→29，<500→31，<550→34，<600→36，<650→39，<700→41，<800→39，<900→51，否则 56。
- G = Math.round((L+M+N)/0.57)。

## 上传与归档硬校验
- 每色 3 张、`all=true`、无 `cbu01.alicdn.com` 占位才可归档。
- 归档到 `_archive/_arch_<offer>/`（含 product_<offer>、_work、recon）；根目录不留 product 副本。
- 成功标志：日志「上传硬校验通过：每色3张、all=true」+「已归档到 ...」。
- audit 默认跳过；复核加 `--audit`。

## 断点续跑
- 某步失败看 `_run_report`；用 `--from` / `--only`，绝不整链重来；`--from/--only` 会先跑 setcfg 重建配置。
- **套装/任意单从失败步续跑（2026-12-03）**：**不要** `puhuo.mjs fill --from`（wrapper 的 new_order --commit 会抹掉 order.row，run_order 报「跳过 puhuo 需要 order.json 已有 row」）。正确：`$env:PUHUO_SPACE_ID='<id>'; node engine/_fill/run_order.mjs --no-recon --fast --from=<步> --archive`（直跑；run_order 收尾已自动 tidy，归档完整、根目录无残留）。若 order.row 为空，先按真实在线行号补进 order.json 再续跑。
- 只补上传时：直连 `engine/_fill/tpl_upload_skc_images.mjs`；count=6 只重跑上传脚本 clearAll 后重传，不重跑整链（见 `skc-images.md`）。

## 跳过/返修
- `choices.route=skip` 时 `stages/fill.mjs` 会在 new_order 前 exit3；不要硬跑。
- 单字段失败走 `repair-mode.md`，不跑本主链。
- **切类目后变种必须重建**：不要在 fill 前手工跑 `cat_pick` 后直接 fill；用 `applyCat:true + decisions.action=switch` 让 run_order 切类并重建，或确认 run_order 的 `manual-items` 路径已补跑 `tpl_fix_colors`。

## 相关
- 图片/上传：`skc-images.md`；改色/变种：`variant-colors.md`；字段与 order：`data-layer.md`；错误码：`params-codes.md`。
