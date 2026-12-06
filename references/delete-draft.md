# 删草稿（跳过商品）

> 适用：整表尺码缺失需跳过、起批量>1 已自动删除；**类目判不出 CAT_UNKNOWN 只设置跳过，不删除**。删草稿前先确认 offer，绝不按行号误删。

## 一、何时删 / 何时不删
- **删**：尺码表扫描 + 自采后仍无真实整表（route=skip）；1688 起批量>1（MOQ_SKIP 自动删）。顺序：设置 skipOffers → 删草稿 → 交付说明列证据。
- **不删**：采集类目不可信、CAT_UNKNOWN 判不出类目；只 route=skip、加 skipOffers、关 tab，保留草稿等人工处理。

## 二、前置（空间与定位）
- 空间只用 `PUHUO_SPACE_ID` / 浏览器脚本内 `globalThis.__PSID`；不读 `_open_from_list.json.spaceId`，不回退 `spaces[0]`，不接管用户窗口/空间。
- 目标行必须按 `detail.1688.com/offer/<offer>` href 唯一命中；命中 0 或多行都停，不按行号。
- 列表页只查当前固定空间的 `popTemu/pageList`（含 draft）；无列表 tab 即停，不新建空间。

## 三、操作
- 脚本入口：`engine/_grab/delete_from_list.mjs`（chrome-ego 浏览器脚本内运行；用 `DELETE_OFFER=<offer>` 覆盖 order.offer）。
- 步骤：定位行 → 滚动到行 → 点「更多」→ 点可见 `li[role=menuitem]`「删除」→ 点确认框「确定」→ **刷新列表** → 按 offer href 回读确实为空。
- 结果写 `_delete_from_list_out.json`：`{ok,deleted,rowGone,refreshed,offer,rowText}`。

## 四、验收与失败处理
- 只有 `ok=true && deleted=true && rowGone=true` 才算删净；刷新后仍存在即停，不重复点、不换方法硬试。
- 找不到「更多」/「删除」/确认按钮：输出 err，保留现场，不盲点坐标、不改用其它菜单项。
- 删除成功后，交付说明写「已设置 skipOffers + 已删草稿 + 刷新核验」；不要口头说已删。
