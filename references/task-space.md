# 空间（TaskSpace）解析与固定（参考 · 新版）

## 原则
- 一个铺货目标只用一个「铺货工作区」；它是 Google Chrome 中**专属独立窗口**（共享 Profile 5 的登录态、书签和扩展），不是用户日常浏览窗口里的标签组。
- 按名字「铺货工作区」锁定，绝不接管用户自己的「Space」、绝不写死 spaceId、绝不取第一个空间。
- 运行时状态不落 _tmp；由脚本自维护 `资料/配置/space_state.json`，chrome-ego 的空间/窗口映射在 `%LOCALAPPDATA%/chrome-ego/spaces.json`。
- 浏览器后端默认为 **Google Chrome + chrome-ego**：常驻小桥 `$CHROME_EGO_HOME/src/daemon.mjs` 连接 Chrome 原生远程调试口（`chrome://inspect/#remote-debugging`）；如设 `BROWSER_BACKEND=ego` 可秒回退旧 `ego-browser`。

## 解析与传递
1. 顶层命令（stages/grab、stages/fill）启动先 resolveSpace()（lib/space-resolver.mjs）：
   - 调 engine/_space/space_resolve.mjs（浏览器脚本内）：listTaskSpaces → 找 name=「铺货工作区」；无则 newTaskSpace 新建独立 Chrome 窗口；返回 {ok,id,name}。
   - resolveSpace 把 id 写入 process.env.PUHUO_SPACE_ID，并写 资料/配置/space_state.json（{name,id}）。
2. lib/ego.runEgo：按 PUHUO_SPACE_ID 注入浏览器脚本内的 globalThis.__PSID（不再读 space.json、不再按名字/新建）。
3. 所有浏览器 step 脚本用 globalThis.__PSID（兜底 process.env.PUHUO_SPACE_ID）；lib/space.pickTask 同样。
4. run_order（纯 Node）取 SPACE_ID = PUHUO_SPACE_ID；未设置即中止。
5. group_run 及各 step 沿用该进程中的 __PSID。

## Chrome 独立窗口隔离
- chrome-ego 将「铺货工作区」绑定到一个专属 Chrome windowId。窗口内新标签通过锚点页 `window.open` 打开，避免 Chrome 原生 Target.createTarget 误把新标签塞进用户当前浏览窗口（实测坑）。
- 绝不遍历、不 claim、不操作其他窗口或用户日常标签；专属窗口若被手动关掉，按 windowId 校验显式失败，不回退到未管理窗口。
- 每个工作区串行执行，天然防止并发撞标签页或 globalThis 互相污染。

## chrome-ego 运行与排障速查
- 诊断：`chrome-ego doctor`（检查 DevToolsActivePort、daemon 状态、spaces）。
- 空间列表：`chrome-ego spaces`。
- daemon 管理：`chrome-ego daemon status|start|stop`。
- Chrome 未启动或关了远程调试：确认 `chrome://inspect/#remote-debugging` 已开启；不要在用户日常浏览窗口里手工找标签。
- Chrome 重开后首次连接：等待 30 秒并提醒用户在 Chrome 弹窗点 1 次「允许」；不关 Chrome 时后续脚本 0 次弹窗。
- 窗口被手动关掉：明确报告 windowId 失效，停止；不要接管用户个人窗口。
- 想回退旧链路：设 `BROWSER_BACKEND=ego`；原 ego-lite 未卸载。

## 关键约束
- 找不到空间/编辑页：抛 SPACE_NOT_FOUND 或预检失败并停止，绝不回退 spaces[0]、绝不接管用户空间、绝不靠新建空间恢复卡死页面。
- fill 前置预检 _space_preflight：只查 PUHUO_SPACE_ID/__PSID 指向的固定工作区里是否有本单 editId 的编辑页 tab；有才继续，否则中止且不写表。
- chrome-ego 已正常继承 process.env，但为兼容 BROWSER_BACKEND=ego 回退，脚本内仍保留 globalThis.__PSID 注入机制。

## 浏览器后端开关（2026-12-05 统一门神）
- 唯一开关：`$BROWSER_GATE_HOME/gate.config.json` 的 `backend`（`chrome` 默认 / `ego` 回退）。
- 优先级：环境变量 `BROWSER_BACKEND` > 该配置 > `chrome`。铺货、核价、1688选品、周报共用同一个开关。
- 核价/选品/周报的启动命令统一为 `node "$BROWSER_GATE_HOME/run.mjs" nodejs ...`（形状与旧 `ego-browser nodejs` 完全一致）。
- 自检：`node "$BROWSER_GATE_HOME/run.mjs" --status`。

## 不抢前台（2026-12-05 用户实测验收）
- 现象：跑铺货时用户自己的页面被反复顶到最前（"一直跳"），无法正常浏览。
- 根因：业务脚本里的 `Page.bringToFront`（open_from_list ×2、grab_1688_detail、delete_from_list、sku_color_images、tpl_fixG、tpl_row_formulas、tpl_fix_colors）会把整个窗口提到前台；`task.newPage()` 新建标签同样会把窗口提前；Chrome 重启后窗口 id 全变导致新建铺货窗口也会弹一次。
- 修复（在 chrome-ego 兼容层，业务脚本零改动）：
  - `Page.bringToFront` / `Target.activateTarget` 直接吞掉（CDP 输入不依赖标签在前台）；恢复旧行为设 `CHROME_EGO_NO_FOREGROUND=0`。
  - `task.newPage()` 优先复用窗口内闲置标签（about:blank / chrome://newtab / 遗留的 detail.1688.com 页）改为原地跳转；关闭复用设 `CHROME_EGO_REUSE_TABS=0`。
- 验收方法（可复现）：跑任务的同时用 Win32 `GetForegroundWindow`+标题每 250ms 采样，只统计标题匹配「店小秘|阿里巴巴|1688|kdocs|WPS」的样本（必须过滤掉用户自己浏览的干扰，否则 32 次误报全是用户自己在切窗口）。实测：一次完整 fill 约 4 分钟、991 采样，我们的页面仅占前台约 1.7 秒、抢前台 1 次（店小秘编辑页自身聚焦），用户全程无感。

## 非 resolveSpace 入口（delete_from_list 等）
- 删除/校验类脚本不经过 resolveSpace 时，只认 `PUHUO_SPACE_ID` 或浏览器脚本内 `globalThis.__PSID`；不读 `_open_from_list.json.spaceId`，不回退 `spaces[0]`，不接管用户空间。
- 找不到列表页（noListTab）时，只查当前固定工作区的 `popTemu/pageList`（含 draft）标签；没有即停，不新建空间、不跨空间搜索。
