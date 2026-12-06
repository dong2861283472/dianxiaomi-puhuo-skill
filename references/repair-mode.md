# 字段级 repair（只补单字段）

> 用途：属性单项（领型/门襟/门襟类型/细节等）失败时，只修该字段，不重跑整链、不重载页面。

## 入口
- `node puhuo.mjs repair --fix=attr:<字段> [--value=<值>] [--order=<order.json路径>]`
- 底层：`stages/repair.mjs` → `engine/_fill/run_order.mjs --repair=attr:<字段>` → `attr_fill` 单字段。

## 硬约束
- 不跑 `new_order` / `setcfg` / `cat_pick` / `fix_colors` / `upload`，不重载页面；只写属性，保持 `row` / `price` / `editId` 不变。
- `new_order.mjs` 在 `PUHUO_REPAIR=1` 时禁止 `--commit`，防止修字段时清表/改行。
- 同字段 `_repair_state.json` attempts>=2 → 写 `_repair_stop.json` 并停，不无限重试。
- 成功只写 `_repair_report.json`；仍失败写 `_attr_failure.json`，交回字段级 `failed[]`（name/expected/got/reason/minimalFix）。

## 取值与回退
- 领型/门襟/门襟类型/细节先 DOM probe；不可选时按 `资料/属性模板/attr_value_map.json` 的 `fallbackChains` 回退（如 29046 领型 v领→深V领→大圆领）。
- 值必须在 `资料/属性模板缓存/<catId>.json` 的 values 原文内；不合法不硬填，直接报错。
