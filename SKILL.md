---
name: dianxiaomi-puhuo
description: 店小秘 Temu 半托与全托铺货工作流，覆盖采集、判定、草稿、验收及返修。
---

# 店小秘 Temu 铺货

这是供 Agent 使用的公开流程说明。执行命令需要已部署的铺货引擎，从操作者配置的 `$PUHUO_HOME` 运行。先确定店铺和托管模式，再读当前环节对应的一份参考文档。

## 托管模式与浏览器

当前流程通过 Playwriter 复用操作者授权的 Chrome 会话。半托与全托分别绑定浏览器身份、店铺及运行目录。任何写入前都要校验实际店铺和托管模式，连接不可用或身份不符时停止。浏览器身份应使用显式配置的持久标识；显示名、邮箱以及当前在线的任意标签页均不足以确认身份。

| 任务 | 引擎入口 | 参考 |
|---|---|---|
| 半托单铺 | `node puhuo.mjs grab` → `judge <catId>` → `fill` | [采集](references/runbook-grab.md)、[判定](references/runbook-judge.md)、[填写](references/runbook-fill.md) |
| 半托批铺 | `node puhuo.mjs auto-batch --n=N --dry-run` 预览；正式运行由操作者授权 | [批次与交付](references/delivery.md) |
| 全托单铺 | `node puhuo.mjs grab --full` → `judge --full <catId>` → `fill --full`（各步骤均加 `--full`） | [全托与半托的区别](references/delivery.md) |
| 单字段、图片或变种返修 | `node puhuo.mjs repair --fix=<字段或模块>` | [返修](references/repair-mode.md)、[变种](references/variant-colors.md) |
| 草稿验收、定时发布核对 | 回读平台状态、整理交付摘要 | [批次与交付](references/delivery.md) |

旧参考文档中的浏览器连接步骤仅适用于当时的后端。当前浏览器和店铺绑定以实际部署为准。

## 执行边界

- 采集后的类目仅供参考。依据原图和供应商规格填写类目判定卡，再由引擎校验类目和必填字段。
- 同色图片必须与实物或标明颜色的参考图一致。尺码表按官方列要求校验，读数冲突或必要资料缺失时记录原因，交给操作者复核。
- 由操作者授权保存草稿。发布、定时提交和删除由操作者决定。验收未通过的草稿保留待复核。
- 依据交付摘要核对草稿、规格图片和归档。发可审核链接前重新确认平台状态。
