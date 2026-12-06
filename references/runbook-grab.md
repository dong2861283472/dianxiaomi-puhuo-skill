# grab 执行手册

> 只在“开始新单/继续铺货/下一个/抓单报错”时读；判类目或填表时不要读本文件。

## 命令与前提
- 工作目录 `$PUHUO_HOME`；入口 `node puhuo.mjs grab`。
- 启动先 `resolveSpace()` 锁定「铺货工作区」（Chrome 专属独立窗口），写 `PUHUO_SPACE_ID`；浏览器脚本内只用 `globalThis.__PSID`。
- 可选 `--skip=offer1,offer2`：把这些 offer 追加进 `_open_from_list.json.skipOffers`。

## 一次抓单流程
1. resolveSpace → 只复用「铺货工作区」，缺失才新建一次；解析不到即停。
2. 读采集箱（只看 <你的店铺名>，跳过公司表 I 列、归档、cursor 已铺）。
3. 逐行点编辑，核对面包屑在线；打开本单 1688 详情。
4. `tpl_recon` 取证：价/运费/克重/货号/供应商/颜色/尺码/属性/主图/内嵌色图；`grab_1688_detail` 抓详情图；生成 `_brief.md`、`_recon_out.json`。
5. 过闸门：验证码 / 起批量 / 非广东 / 颜色数 / 缺价重货号 / 预检 CAT_UNKNOWN。

## 闸门与动作
| 闸门 | 结果 | 动作 |
|---|---|---|
| 1688 验证码 | exit4 CAPTCHA | 停止，人工过验证后重抓；不生成脏 brief |
| 起批量 > 1 | exit5 MOQ_SKIP | `delete_from_list.mjs` 删商品，关 tab，下一单 |
| 非广东 | exit2 SKIP | 关 tab，换下一款；不删草稿 |
| 颜色 > 20 | exit2 SKIP | 跳过换款；不删草稿 |
| 缺价 / 缺重 / 缺货号 | exit1 BLOCK | 停工补 1688 信息 |
| 预检 CAT_UNKNOWN | exit2 SKIP | 关 tab；**不删草稿**，类目交 judge/人工重判 |

## 成功输出
- `GRAB_OK {offer,editId,supplier,price,weight}`。
- 文件：根目录只保留 `_brief.md`（agent 只读它）；`order.json` / `_recon_out.json` 等自动进 `_work/<offer>/`，fill 会自动 hydrate，不要主动去找。
- 退出码：0 成功；1 脚本错；2 无可铺草稿/跳过；3 全跳过；4 验证码；5 MOQ_SKIP 已删。

## 相关
- 空间异常：`task-space.md`；脚本职责：`scripts.md`；错误码/历史坑：`params-codes.md`。
