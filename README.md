# dianxiaomi-puhuo-skill

> 店小秘（Dianxiaomi）**Temu 半托管**铺货流程的 AI Agent 技能包：把「抓单 → 判类目 → 填表 → 上传硬校验 → 归档」这套人工流程，固化成 Agent 可以照着执行的**路由 + 硬闸门 + 判据**。
>
> 这不是爬虫合集，也不是 SaaS。它是一份**写给 Agent 的操作规程**：什么时候该读哪一份文档、什么条件下必须停手、判定错了会在哪一步被拦住。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-lightgrey.svg)
![Node](https://img.shields.io/badge/node-%E2%89%A518-brightgreen.svg)
![Agent](https://img.shields.io/badge/agent-skill-8A2BE2.svg)

---

## 2026-12-29 更新

[新版技能入口](SKILL.md) 覆盖半托与全托单铺、Playwriter 店铺身份校验、半托批次交付以及定时发布状态回读。执行需要单独部署铺货引擎。[批次与交付说明](references/delivery.md)

下文保留原版半托工作流和设计背景。当前浏览器绑定、托管模式与命令以新版入口为准。

## 一、它解决什么问题

半托管铺货真正的成本不在"填得快"，而在**填错了要真金白银赔**：类目错一档、尺码表少一张、SKC 图串了色、同一单重复上传，任何一条都会变成售后与罚款。

这份技能包把踩过的坑固化成三类东西：

| 类型 | 作用 | 例子 |
|---|---|---|
| **路由**（`SKILL.md`） | 一次只读命中的那一份文档，不通读、不浪费上下文 | 30 秒路由表：用户说"继续铺货"→ 只读 `runbook-grab.md` |
| **硬闸门**（precheck / gate） | 写入前阻断，判不出就不做 | 类目 29018 必须连帽证据；套装 29046 必须双尺码表；判不出 → `CAT_UNKNOWN` → `route=skip` |
| **判据**（references） | 把"凭感觉"变成可复查的判定卡 | 颜色只写基础色名、套装优先、脏混款只取单一类目、亲子只做大人 |

---

## 二、链路

```mermaid
flowchart LR
    A[采集箱草稿] -->|grab 抓单| B[1688 取证<br/>_recon_out.json]
    B --> C{judge 判定<br/>类目/尺码/颜色/route}
    C -->|skip| X[跳过并留证<br/>不删草稿/按规则删]
    C -->|single / set| D[fill 填表]
    D --> E[SKC 图裁剪与上传]
    E --> F[上传硬校验<br/>每色 3 张 + all=true]
    F -->|通过| G[归档 _archive/_arch_offer]
    G --> H[人工保存 / 发布]
    F -->|不通过| D
```

四个可执行段落：**grab（取证）→ judge（判定）→ fill（落地）→ repair（单字段返修）**，另有 delete（删草稿）与 audit（提交前审核）两个旁路。

---

## 三、四条硬边界（整个设计的地基）

1. **只写自有店铺，只做 S–2XL 标码；编辑页绝不刷新；未授权不保存、不发布。**
   Agent 的终点是「上传硬校验通过 + 已归档」，**保存与发布永远是人来点**。
2. **单进程单空间。** 同一单同一时刻只跑一个 fill，绝不并发；`job_kill` 后不立刻重跑。并发会撞任务空间，两个进程互相覆盖状态。
3. **只看完成态。** 状态判断只在 job `status=completed` 之后做，禁止中途抢看结果下结论。
4. **交付即止。** 归档完成就交付，不再事后翻报告；但**跳过单必须写清 skipOffers、是否删草稿、扫描/自采证据**，估算列必须写口径。

---

## 四、三条最硬的判定规则（体现这套东西的"密度"）

### 1. 类目：先判定卡，后查 id

采集来的类目**不可信**，一律按下面的顺序：

1. 只读【主图 + 1688 属性】得出：品类词 / 件数（单件|两件套）/ 帽型（连帽|无帽）/ 领型 / 袖长 / 版型；
2. 再查 `catId`；
3. `公司类目映射_参考.csv` **仅用于查 id / 核对，禁止当判定依据**，更别照候选直接选。

> 典型坑：旧口径"卫衣一律推 29018"会把 **无帽 / V 领 / 半拉链 / 立领卫衣** 全带偏——它们应该走 29062。
> 选完由 judge 按 `precheck_rules.json` 的 `catGates` **写前阻断**：29018 必须连帽证据、套装 29046 必须双表、单件单表、40469 需要衣长。
> 判不出 → `CAT_UNKNOWN` → `route=skip` + 记 `skipOffers` + 关 tab + **不删草稿**。

### 2. 尺码：整表缺失才 skip，缺列才估算

先看 `sz_candidates.py` 的 `tableFound`；为 false 就用详情抓取自采 + **做带文件名的联系表逐张看图**；两轮都没有，才算整表缺失 → `route=skip`、记 skipOffers、**删草稿**。
只有整表存在、个别必填列缺失时，才允许派生，并**标注「估算」**。

### 3. 取图：不看图不许配

SKC 图默认走**详情图模特图**：做带文件名的联系表，**逐张看图定色**，写 `picks_source.json`（含 `_meta.verifiedBy: "agent-vision"`）。

- 每色优先 3 张不同；实在没有就同 1 张复制 3 张；
- **禁中文水印图**；
- 某色详情无模特图 → 用该色 1688 官方色图 ×3 补齐；
- **不同色源图 md5 不可相同**（撞图就剔除该色，或对平铺图左右裁半得两张不同图）。

缺 `picks_source.json` / 映射不全 / picks 与映射不一致 / 多色同图（md5 相同）/ 缺图 —— 执行层**直接拒绝上架**，不给你"先上了再说"的机会。

---

## 五、目录结构

```
.
├── SKILL.md                     # 入口：30 秒路由 + 硬边界 + 交付闸门
├── references/                  # 按任务分册，一次只读命中那一份
│   ├── runbook-grab.md          # 抓单：命令/闸门/退出码
│   ├── runbook-judge.md         # 判 5 项、两个凭证文件、类目与尺码
│   ├── runbook-fill.md          # fill 链路/核价/上传/归档/断点续跑
│   ├── attribute-rules.md       # 属性值、克重、主图依据
│   ├── size-charts.md           # 整表缺失/必填列/套装双表
│   ├── skc-images.md            # 官方色图/裁剪/上传/失败重传
│   ├── variant-colors.md        # 改色/变种/颜色顺序漂移
│   ├── task-space.md            # 任务空间解析与固定
│   ├── data-layer.md            # choices/order/decisions 字段（零代码换单）
│   ├── params-codes.md          # 字段/错误码/重量/核价/历史坑
│   ├── scripts.md               # 脚本职责与产出
│   ├── kdocs-api.md             # 在线表 AirScript 读写
│   ├── audit-script.md          # 提交前审核
│   ├── delete-draft.md          # 删草稿
│   ├── repair-mode.md           # 单字段返修
│   └── refactor-20261130.md     # 历史重构记录（不建议用于当前执行）
├── tools/
│   └── wps-airscript-client.js  # WPS 金山文档 AirScript 客户端（可独立复用）
├── docs/
│   └── architecture.md          # 分层架构、数据流、状态机
└── examples/
    ├── choices.sample.json      # 每单唯一要填的数据文件
    ├── decisions.sample.json    # 判定凭证骨架
    └── sku_seq.sample.json      # SKU 序号台账
```

> **范围说明（重要）**：本仓库是这套流程的**技能层（Skill / 规范 / 判据）+ AirScript 客户端**。
> 执行层脚本（`puhuo.mjs`、`engine/_grab`、`engine/_fill` 等）属于私有业务工程，**未包含在本仓库**。
> 所以 `references` 里出现的 `node puhuo.mjs grab` 是**流程语义**，不是本仓库可直接运行的命令。

---

## 六、快速开始（把技能挂到你的 Agent 上）

### 1. 前置条件

- Windows 10/11，Node.js ≥ 18，Chrome
- 店小秘账号（Temu 半托管店铺）
- 1688 采集箱里已有待铺商品
- （可选）WPS 金山文档在线表 + AirScript 脚本，用于核价与台账

### 2. 放置技能

```powershell
# 以支持 Agent Skill 的客户端为例：把整个目录放进 skills 目录
git clone https://github.com/dong2861283472/dianxiaomi-puhuo-skill.git
# 然后让 Agent 加载 dianxiaomi-puhuo 这个 skill
```

### 3. 环境变量（文档里的占位符对应你自己的路径）

| 占位符 | 含义 |
|---|---|
| `$PUHUO_HOME` | 你的铺货工作目录（原文档里是作者本机的绝对路径） |
| `$CHROME_EGO_HOME` | chrome-ego 工具目录（Chrome 原生调试口桥接） |
| `$BROWSER_GATE_HOME` | 浏览器后端统一切换开关目录 |

执行层还认这几个环境变量：`BROWSER_BACKEND`（默认 `chrome`，设 `ego` 回退）、`EGO_BIN`、`PY_BIN`、`NODE_BIN`、`PUHUO_SPACE_ID`、`PUHUO_SKIP_SHOP_GATE`（仅人工确认时跳过店铺闸门）。

### 4. 典型对话

```text
用户：继续铺货，下一个
Agent：→ 命中路由 runbook-grab.md → 执行 grab → 输出 GRAB_OK → 只读 _brief.md
用户：判一下这单
Agent：→ 读主图/尺码表 → 写 choices.json + decisions.json → 类目闸门自检
用户：填
Agent：→ 执行 fill → SKC 上传 → 回读每色 count → 归档 → 报"上传硬校验通过 + 已归档"
```

---

## 七、为什么值得做成"技能"而不是"脚本"

- **上下文经济**：铺货的细节足够写满一本书，但单次任务只需要其中一页。路由表让 Agent 一次只读一页，长任务才不会把上下文烧光。
- **失败可归因**：每个退出码都有语义（`exit2` = 主动跳过、`exit1` = 阻断、`CAT_UNKNOWN` = 判不出），跳过单必须留证据，而不是"跑挂了"。
- **判据可审计**：判定不是"模型觉得"，而是落成 `decisions.json` 里的 `category.action`，由 `assertCategoryGate` 写前校验。
- **人可以随时接手**：所有中间态都是 JSON / Markdown 落盘的，人看一眼就知道 Agent 卡在哪一步。

---

## 八、脱敏说明

本仓库由一套**真实在跑的**生产流程整理而来，发布前做了统一脱敏：

| 处理 | 说明 |
|---|---|
| 本地绝对路径 → 占位符 | `$PUHUO_HOME` / `$CHROME_EGO_HOME` / `$BROWSER_GATE_HOME` |
| 店铺名 → `<你的店铺名>` | 不含任何真实店铺标识 |
| 编辑页 id → `<示例ID>` | 内部 id 不外泄；1688 商品号属公开编号，保留 |
| 历史废稿剔除 | 12 份 `*.bak_*` 与 `references/_old` 未收录 |
| 凭据 | **本仓库不含任何 token / cookie / 密码 / 账号** |

---

## 九、合规声明

- 本项目用于**自有店铺**的运营自动化，遵守平台规则；不包含绕过验证码、风控或权限的手段。
- 平台页面结构与规则随时会变，文档里的判定口径以**你实际看到的页面**为准。
- 涉及**保存 / 发布 / 付款**的动作一律由人执行，本项目不代替人做不可逆操作。

---

## 十、License

MIT © 2026 dong2861283472
