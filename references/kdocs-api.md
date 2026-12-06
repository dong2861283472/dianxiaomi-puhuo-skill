# Kdocs 表 API 模式（AirScript webhook，纯 HTTP 编辑在线表格）

**以后改「在线表格」都用这套：不模拟键鼠、不占剪贴板、不用开浏览器。**（2026-11-29 打通）

## 一、两个脚本分工（不能合并）
WPS 一个文档里 1.0 / 2.0 不能合成一个脚本，所以放两份、共用一个 doc 级 token：
- **2.0 脚本**：写值、写公式、核价 G、**样式(copyPaste)**、读表、去重 —— 除图片外全部。
- **1.0 脚本**：**只用于 `insertImage` 插图**。⚠ 不同文档的 1.0 插图脚本参数名不一：本表认 `imageData`，**公司总表的插件认 `url`**；`kdocs_api.insertImage` 已同时传 `imageData/url/src/imageUrl` 兼容。插图后 DISPIMG 异步生成，需等 ~3-4s 再回读（puhuo 已 sleep 3.5s）。
- token 是**按文档**的（同一文档内 2.0/1.0 通用）；半年过期，需手动续。

## 二、配置 资料/配置/kdocs_api_config.json（换表要整份换）
```json
{ "base_url":"https://www.kdocs.cn", "file_id":"<文档token>",
  "script_id":"<2.0脚本webhook里的script_id>",
  "image_script_id":"<1.0脚本webhook里的script_id>",
  "token":"<脚本令牌>", "sheet":"工作表1" }
```
- file_id：`https://www.kdocs.cn/l/<token>` 里的 token，或 webhook 链接 `/file/{file_id}/` 那段。
- script_id：脚本名右侧「•••」→「复制脚本webhook」→ `https://www.kdocs.cn/api/v3/ide/file/{file_id}/script/{script_id}/sync_task`。

## 三、★换一张新表要重新部署（一次性）★
AirScript 里的东西是**绑这张表的**，换表要新表上重做：
1. 打开新表 → 效率→高级开发→AirScript脚本编辑器。
2. **文档共享脚本**（不是「我的脚本」，个人脚本没有 webhook/令牌）→ 新建 **AirScript 2.0** 脚本 → 贴 `wps_airscript_client_api.js`(60KB) → **保存(Ctrl+S)**。
3. 同法再新建一个 **AirScript 1.0** 脚本 → 贴同一份 JS → 保存（插图用）。
4. 「脚本令牌」生成/复制 **token**（半年有效，过期续）。
5. 两个脚本各「•••→复制脚本webhook」→ 得 **2.0 的 script_id** 和 **1.0 的 script_id**。
6. 表右上「分享」→ 允许编辑；「无需服务授权」默认即可。
7. 改 `资料/配置/kdocs_api_config.json` → `node engine/kdocs_api.mjs` 自检应打印 SELFTEST PASS。
- **坑**：脚本没保存到云端 → 调用报 `{"errno":10000,"msg":"script is nil"}`。
- **新店迁移**：等有自己的店/表，同样 5 步一次搞定，之后长期用同一 token。

## 四、协议
`POST {base}/api/v3/ide/file/{file_id}/script/{script_id}/sync_task`
Header `Content-Type: application/json` + `AirScript-Token: {token}`
Body `{"Context":{"argv":{"function":"<fn>","address":"A1","value":..,"values":[[..]],"thisSheetName":""}}}`
回 `{"data":{"result":[{success,value|values|formula|message}]}}`（数组取第 0 个）

## 五、engine/kdocs_api.mjs 导出
`getCell/setCell/getRange/setRange/readRow/writeRow/readColumn/findBlankRow/copyPaste/clearContents/getFormula/setFormula/call`（走 2.0）；`insertImage(address, 图片URL)`（走 1.0，**必须传 URL，base64 无效**）。

## 六、★填一行的正确配方（纯 API）★
1. `copyPaste("A{prev}:P{prev}","A{row}:P{row}")` —— 整行复制：**样式/边框/日期格式/公式/C列图片公式全带过来**。
2. `setRange("A{row}:L{row}", [sku,"","","",日期序列号,"","","",link,supplier,weight,cost])` —— 覆盖变化的值（写值不清格式；C 留空）。
3. `clearContents("C{row}")` 清掉复制来的旧图 → `setCell("G{row}", 核价)`（读回 L/M/N 算 G=round((L+M+N)/0.57)）。
4. `insertImage("C{row}", 主图URL)` —— 1.0 插图，生成 `=DISPIMG("ID_..",1)`。
- 日期列 E 写 Excel 序列号（1899-12-30 起），配合 copyPaste 带来的日期格式显示为日期。
- 逐项 `setCell*`（字体/边框/背景/数字格式）也能设样式，但调用多、要知准确颜色字体，**不如 copyPaste 整行**。

## 七、已接入脚本（表部分全纯 API）
- `engine/_fill/puhuo_one.mjs`：**纯 API 全行填**（copyPaste 样式 + 覆盖值 + 算G + 1.0 插图URL）；有 recon overrides 时**不碰浏览器**。自检 `ok.allPass`（sku/核价整数/毛利/重量/成本/图片）。
- `engine/_fill/puhuo_run.mjs`：防重扫 I4:I500 → `KD.readColumn`；再调 puhuo_one。
- `engine/_fill/audit.mjs`：表格真值 A{row}:P{row} → `KD.readRow`，不需 kdocs 标签页/剪贴板。
- 备份：`*.bak-<时间戳>`。剪贴板老路仍保留可回退。

## 八、实测基准（offer 918480352414 → 第245行）
SKU `GZQS7-QS5150C`、核价 288、毛利 33.06%、成本 91(85+6)、重量500、主图 DISPIMG 已插、样式同其它行、allPass=true，`node engine/_fill/puhuo_one.mjs` 纯跑无浏览器。
