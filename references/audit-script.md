# 提交前审核脚本（以表格为唯一真值源）

用途：铺货完成后、提交前必跑；以《<你的店铺名>上架表格》对应行为唯一真值源，交叉核对店小秘编辑页，任一 FAIL 就停下修正。用户明确：错误会造成真金白银损失，审核不可省。

## 文件与运行

- `$PUHUO_HOME/audit.mjs`（审核逻辑）+ `$PUHUO_HOME/audit_config.json`（配置）。
- 换商品只改配置：`editId`、`row`、`expect`（size、suggestPrice、currency、stocks、skuClassQty、sizes，走 `--attr` 时还有 `attrs`）。
- run_order 链内已自动跑 audit；单独跑：
  ```powershell
  cd "$PUHUO_HOME"; chrome-ego nodejs -e "await import('file:///$PUHUO_HOME/engine/_fill/audit.mjs')" > _tmp/<offer>/audit_out.txt 2>&1
  ```
  落文件再用 read 工具读（stdout 长，避免控制台截断）。
- 脚本开头 `listTaskSpaces()`，固定 `spaces.find(s => s.id === (__PSID ?? 0)) || spaces[0]`（**不按 recentTabTitles 匹配**），`user`→claim、其余→taskSpace 接管，不新建。
- 输出 `allPass: true` 才算完成；FAIL 时逐项看 `name`/`ok`/`detail` 修正后重跑。

## 13 项核对（`--no-attr`）/ 14 项（`--attr`）

1. 表格 sku 非空
2. 核价为整数
3. 申报价格 = 表格核价（曾误填页面旧值 77.99，正确 277）
4. SKU 前缀 = 表格 sku
5. 尺码集合 = `expect.sizes`（商家实际码，顺序一致）
6. 变种行数 = 颜色数 × `expect.sizes.length`
7. 重量 = 表格 K 列（件重尺「重量(g)」列或尺码图分码最大值，如 380/430/555，非体积 988）
8. 尺寸 40/30/2
9. 建议售价 99
10. 货币 USD
11. 三仓库存 500
12. SKU分类 1
13. 两个尺码表已保存（单件/连衣裙为对应数量）
14. **必填属性无空**（仅 `--attr` 时）：见下节

> 重量项 FAIL：核对表格 K 列是否为最大克重（先 K 后 G），再定点改店小秘重量，改完立即重跑到 14/14（`--no-attr` 13/13），不重填整单。

## 关键：按内容特征解析变种行（SKU）+ 按表头映射（颜色/尺码/仓库）

曾因按 `td[0]/td[1]/...` 固定列索引解析变种表，导致「行数/尺码集合对不上，但页面看着是对的」——是解析错位。现做法：

- **SKU**：在行内 input 值中找「以字母开头、含 `-`」的字符串 `/^[A-Za-z].*-/`（唯一可靠，不受列序影响）。
- **颜色 = td[0]、尺码 = td[1]**（当前布局稳定）；若表头顺序变化，先按表头文字建映射再取值。
- **尺码判定按 `expect.sizes`**，不硬编码 S–XXL 五码（商家只到 XL 时 5 码判断必然误报）。
- **价格**：找纯数字 `/^\d+(\.\d+)?$/`。

## 第 14 项「必填属性无空」（走 `--attr` 时）

- 在「产品属性」表单（`input[name="productAttrSearchSearch"]` 的 `closest('form')`）内，`row.querySelector('.attr-label')` 取标签，`required = label 含 '*' 或 .ant-form-item-required`，值读 `.ant-select-selection-item[title]`；空即记缺。
- **排除**：里料/里衬/面料纹理/面料克重/品牌名（默认项）；颜色/尺码属变种维度、不在属性表单里，不计入。
- **未列入 `expect.attrs` 的真实必填项**会标 `[未列]` 并计缺——agent 漏列会被抓出来，不再静默通过。注：`基布成分` 已于 2026-12-03 全局排除（缓存不再包含），不再作为必填校验项。

## 审核通过后的图片证据（必做）

- 跑 `engine/_fill/tpl_verify_skc_proof.mjs`（读 `order.json` 的 editId/outDir/colorMap，不要手改模板）回读每色 `img[src]`（≥3 张、哈希名、无 alicdn）并截图 `skc_proof.png`。
- 若 ownership 为 `user` 先 `claimTaskSpace`、`agentDelegatedToUser` 先 `takeOverTaskSpace`，否则报 `Control of this task space is with the user …`。
- 汇报给每色图片数表格 + 是否全在店小秘图床 + 截图。不以「截图空白」判失败，以回读 `src` 为准。

## 剪贴板时序误报

- 审核脚本若出现「全部 false」，而页面/表格实际已填好，多为剪贴板读取时序未就绪，不是真失败。
- 不要据此重填或覆盖；另写只读复核（读单元格/页面 input），不写临时流水线脚本。

## 结论汇报

输出 `allPass` 与逐项 `name`/`ok`/`detail`；任一 FAIL 列出失败项与实际值（如「申报价格 实际 77.99，应为 277」「重量 实际 390，应为 430」），不得直接宣布完成。全部通过再进入提交，并附 SKC 图片证据。
