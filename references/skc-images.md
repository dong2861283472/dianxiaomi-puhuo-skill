# SKC 图片（默认详情图模特图；缺色用官方色图×3 补齐）

店小秘自动采集图颜色常不对应。**现行口径（2026-12-04 起）：默认走「详情图模特图」路**——逐张看图定色、每色优先 3 张不同、实在没有就同 1 张复制 3 张、**禁中文水印图**；**某色详情没有模特图 → 用该色 1688 官方色图×3 补齐（A策略）**；**不同色源图 md5 不可相同**。模特图路闸门生效：每色 picks≥3、必须有 picks_source.json（verifiedBy=agent-vision）、picks 与 source 首图一致、多色 md5 互异，否则 stages/fill 拒上架。官方色图不再是无脑默认，只在「补缺」时用。

## 零、模特图路（默认，先做这个）
1. 详情图在 `product_<offer>/collected/`；用联系表看图：`python _tmp/gen_msheet.py <detail目录>` 生成带文件名小图，逐张看定色。
2. 每色选「干净、无中文字、真人模特」的图；能 3 张不同就 3 张，只有 1 张就同 1 张复制 3 张。
3. 图拷成 `collected/models/<英文色>.jpg`；写 `collected/picks.json`（每色数组≥3，如 ["models/red","models/red","models/red"]）；写 `collected/picks_source.json`（`_meta.verifiedBy:"agent-vision"` + 每色→picks 首图同值）。
4. 某色实在无模特图 → 走「一、官方色图」只抓该色，仍×3（A策略）。
5. 不同色 picks 首图 md5 必须不同；官方撞图则剔除该色，或对平铺图左右裁半得两张不同图。
6. choices 写 `useModelImages:true` + `imageRoute:{mode:"model"}`。

## 一、补缺：取官方色图（某色无模特图时用，A策略；engine/_fill/sku_color_images.mjs）

`$PUHUO_HOME/sku_color_images.mjs`：

- 读 `order.json`（`offer` / `outDir` / `colorMap` 颜色键=目标颜色）。
- 到 1688 详情页取每色 **颜色 swatch 缩略图 URL**（含 shadowRoot 递归；swatch 懒加载，脚本已滚动触发）。
- **把 swatch 缩略图 URL 去掉末尾 `_sum.jpg` 即该色全尺寸原图**（如 `.../O1CN...-0-cib.jpg_sum.jpg` → `.../O1CN...-0-cib.jpg`，实测 150~190KB、各色 distinct）。
- 一色一张复制 3 张，写 `<outDir>/collected/skcolor/s<idx>.jpg` 与 `<outDir>/collected/picks.json`；同时出 `_sku_color_report.json`（每色 url/字节/尺寸）。**不裁剪**（去脸/去中文由用户自裁；3:4 由 `tpl_crop_skc.py` 统一裁 1340×1785）。
- 运行：`chrome-ego nodejs -e "globalThis.__PSID=0; await import('file:///$PUHUO_HOME/sku_color_images.mjs?t='+Date.now())"`
- run_order 在 crop 前、无 picks 时会自动 best-effort 跑它；某色没抓到会在日志列出 `failed`，crop 对那色回退用采集图。

> ⚠ **picks.json 残留坑（2026-11-30）**：`run_order` 仅在无 picks 时才跑 `sku_color_images`。若 `collected/picks.json` 已存在（例如上一轮失败单遗留的详情图 picks），整链或补跑会直接沿用旧 picks、跳过取官方色图。要官方色图：重跑前先备份并删 `collected/picks.json` → 单跑 `engine/_fill/sku_color_images.mjs` → crop→upload→audit。

> 📐 尺寸：官方色图源约 1784×1785/300KB，`tpl_crop_skc.py` 裁成 1340×1785·~300KB，**不小**；若看到“图小”多半是 C 列主图用了 800×800 的 webp 缩略图，改用大图。

## 二、裁剪（tpl_crop_skc.py）

- 按 `order.json` + `color_order.json` 把每色图裁成 1340×1785 (3:4) 到 `product_<offer>/by_color_34/c<ri>_<k>.jpg`。
- 图源优先级：`collected/picks.json` 指定（官方色图 / 改色单手工指定）> `pullDir/ri<ri>_1.jpg`（采集图，颜色未变单的兜底）。
- picks 里可写 `skcolor/s1` 这样的子目录名（脚本按 `collected/<名>.jpg` 找图）。
- 某色缺图/文件不足时输出 `{"error":"图不足/缺文件"}`，run_order 会中止 crop（禁止兜底糊图导致颜色错）。

## 三、上传（engine/_fill/tpl_upload_skc_images.mjs，唯一可行链路）

> 旧 `waitForFileChooser` 链路在长列表（12 色 60 行）会连续 `timed out after 10000ms`，不可靠；现固定脚本用下面链路并全量跑通（12 色 ×3 张 `all:true`）。

1. 每次点击前 `await d.keyboard.press('Escape')`（3 次，间隔 120ms），关掉残留下拉/菜单。
2. 目标颜色行里给「选择图片」按钮打标记，`row.scrollIntoView({block:'center'})`，**取按钮 `getBoundingClientRect()` 后用 `d.mouse.click(x, y)` 点击**（长列表虚拟滚动时 `d.click` 会 `ElementResolutionError`）。
3. 下拉出现后，找可见「本地图片」菜单项，**必须用 JS `el.click()`**（坐标点击会向下错一格点到「网络图片」弹「从网络地址(URL)选择图片」）。
4. **点菜单项前先把 `#localFileUploadInp.click` 猴补丁成空函数**，否则会弹 Windows「打开」文件对话框且不消失（曾严重影响使用，必须规避）。
5. 等 400ms 后 `d.setInputFiles("#localFileUploadInp", [f1, f2, f3])`（店小秘全局隐藏 input，这是唯一有效目标）。
6. 上传后等约 3.2s 回读该色行 `img[src]`：**`count==3` 且 `noAlicdn==true`**（哈希名、无 `cbu01.alicdn.com`）才算过；每色最多 4 次重试。
7. 全部颜色 `all=true` 后 `page.screenshot({ path: '<outDir>/skc_proof.png' })` 留证。

已固化：`$PUHUO_HOME/tpl_upload_skc_images.mjs`（清空全部 + 按 `data-row-index` 逐色上传 + 回读 + 截图）。改顶部 `EDIT_ID` / `OUT_DIR` / `colors` 即用（setcfg 也会改写）。先跑模板，不要临时搭脚本。

## 四、清空与网络异常

- 清空：先点表头「批量」（`.img-options-action-btn.ant-dropdown-trigger`）→「清空图片」→ 确认框「您确定要清空全部Skc图片吗？」点「确 定」（这个框的「确定」带空格，与批量弹窗的「确定」不同）。菜单懒渲染，必须先点开「批量」DOM 里才有「清空图片」。只在上传前做一次；残留可逐行 `a.icon_delete` 删。
- 网络异常/限流：店小秘偶发「错误：网络异常」，清空成功但一张没传上。停脚本，等一会儿用单张上传测网络；恢复后重跑，每张间隔 1500ms 并带 3 次重试，跳过已传上的图。
- 上传抖/空间不足：某色 `count=0` → 直接再跑一遍（会重清空重传）；提示「图片空间不足」→ 停手让用户清理，恢复后只补上传+verify+audit，不清空其它。

## 四之一、上传失败/重复上传最小处理（2026-12-03）
- **只补上传、不整链重跑**：`run_order --only=upload` 被 PageEvaluationTimeout 或旧 ESM 加载器问题拦住时，直接 `chrome-ego nodejs -e` 导入 `engine/_fill/tpl_upload_skc_images.mjs` 重跑上传，回读 `_upload_result.json`。
- **某色 count=6（重复）**：不要重跑整链；再跑一次上传脚本会先 `clearAll` 再按色上传，回读每色 `count==3`、`all=true` 即止。
- 上传前确认 `by_color_34` 每色 3 张齐全；缺图先补裁剪，不硬传。

## 五、验收与证据

- **engine/_fill/audit.mjs 不查 SKC 张数**：以上传回读为准（每色 count==3、noAlicdn=true、final=3/all=true）；**不截图审、不 read_image**（用户 2026-11-30，仅怀疑异常时才截图查）。
- 某色 9 张（3×3）说明该行被重复上传，清空该行重传，不许口头说「已上传」。
- `engine/_fill/tpl_verify_skc_proof.mjs` 回读每色 `img[src]`（≥3 张、哈希名、无 alicdn）并截图。
- 归档后证据路径：`_archive/_arch_<offer>/product_<offer>/skc_proof.png`；归档后要补传时，先把 `_archive/_arch_<offer>/product_<offer>/by_color_34` 复制回 `$PUHUO_HOME/product_<offer>/`，再单跑上传 → verify → audit，不要整链重跑，也不要把已归档目录 mv 回根目录（接管后会丢 edit tab，报 `Error: no edit tab`）。

## 六、长耗时调用：显式 timeoutMs

- SKC 上传、resize、批量回读这类长调用，`ops`/命令显式给超时：上传 420000、resize/批量浏览器 300000、audit 180000；被 120s 打断先 `glob` 回读 `by_color_34/*.jpg` 张数（=色数×3）确认已完成，不要盲目重跑。
- 大段 JS 先写进 `.mjs` 文件再 `chrome-ego nodejs -e "await import('file:///…')"` 跑，不塞进内联 `-e`。

## 七、禁用清单（实测失败路径）

| 禁用做法 | 实测后果 |
|---|---|
| 写死/过期坐标点击 | 按钮在视口外或坐标过期 → 误点到别的行、图传错色。正确：每次点击前 `scrollIntoView` 后现取 `getBoundingClientRect()` |
| `page.waitForFileChooser` 包在坐标点击外 | `timed out after 8000/10000ms`，长列表必超时 |
| `setInputFiles` 打任意 `input[type=file]`（不先点行选色） | 打不到目标行隐藏 input，行内图片数不变 |
| JS `el.click()` 点在「选择图片」按钮本身 | 触发 chooser 但被取消 `This action opened a file chooser…` |
| 不清残留下拉就连续点 | 出现多个隐藏「本地图片」菜单项，状态越来越乱 |
| 依赖 `d.locator` | 兼容层无此 API，`TypeError: d.locator is not a function`；继续用 `evaluate`/`mouse`/`setInputFiles` 口径 |
| 选择器写成 `css=[data-skc-target=1]`（无引号） | `ElementResolutionError` |

**单色失败只补传该色**：某色 `ElementResolutionError` / count<3 / 混进 alicdn 时，只针对该 `ri` 补传，不整单重跑、不清空全部；仍报错就把选择器改成带引号的 `css=[data-skc-target="1"]` / `[data-row-index="1"]` 重试。

## 八、resize 到 1340×1785（PIL，不裁脸）

```python
from PIL import Image
TARGET=(1340,1785); tr=TARGET[0]/TARGET[1]
w,h=im.size
if w/h>tr: nw=int(h*tr); x=(w-nw)//2; im=im.crop((x,0,x+nw,h))
else: nh=int(w/tr); y=int((h-nh)*0.35); im=im.crop((0,y,w,y+nh))
im=im.resize(TARGET,Image.LANCZOS); im.save(out,quality=92)
```
露全脸先裁到半脸再走上面流程；脚本放根目录 `resize_34.py`。
