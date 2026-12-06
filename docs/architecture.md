# 架构与数据流

> 本文件说明这套技能包背后的执行结构。执行层脚本不在本仓库内，这里只描述**语义分层**与**数据契约**。

## 1. 分层

```mermaid
flowchart TB
    subgraph S1[技能层 · 本仓库]
        SK[SKILL.md 路由]
        RF[references/ 判据与手册]
        EX[examples/ 数据契约样例]
    end
    subgraph S2[执行层 · 私有工程]
        ST[stages/ 编排<br/>grab / judge / fill]
        GR[engine/_grab<br/>开单 · 1688 取证 · 详情图]
        FL[engine/_fill<br/>属性 · SKU · 尺码表 · SKC 图 · 上传]
    end
    subgraph S3[外部系统]
        DX[店小秘 编辑页]
        AL[1688 商品页]
        KD[WPS 在线表 / AirScript]
        CH[Chrome + 调试桥]
    end
    SK --> RF
    SK --> ST
    RF --> EX
    ST --> GR
    ST --> FL
    GR --> AL
    FL --> DX
    FL --> KD
    GR --> CH
    FL --> CH
```

## 2. 一次铺货的状态机

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Grabbed: grab 成功 (GRAB_OK)
    Draft --> Blocked: 验证码 / 起批量 / 预检失败
    Grabbed --> Judged: 写 choices + decisions
    Judged --> Skipped: route=skip (类目判不出 / 整表尺码缺失)
    Judged --> Filling: route=single|set|set_single_piece
    Filling --> Uploaded: 填表 + SKC 上传
    Uploaded --> Verified: 每色 count 回读通过
    Uploaded --> Filling: 回读不符 → 重传 / 返修
    Verified --> Archived: 归档 _archive/_arch_<offer>/
    Archived --> [*]: 交人工保存/发布
    Skipped --> [*]: 记 skipOffers + 证据
```

## 3. 数据契约

每单只产生少量 JSON，全部落盘、可复查：

| 文件 | 谁写 | 作用 |
|---|---|---|
| `_recon_out.json` | grab | 1688 真值：价/运费/克重/货号/供应商/颜色/尺码/属性/主图/内嵌色图 |
| `choices.json` | 人 / Agent | **唯一每单要填的数据文件**：title / cnName / chartValues / sizes / colors / weight / attr |
| `decisions.json` | judge | 判定凭证：`category.action` 等，供写前闸门校验 |
| `order.json` | new_order | 当前单共享文件，由 recon + 词典生成（sku / colorMap / expect / charts） |
| `picks.json` / `picks_source.json` | 选图 | 颜色 → 图文件映射 + 看图凭证（`verifiedBy: agent-vision`） |
| `_run_report.json` | fill | 每步 ok / 耗时 / 结果，`allPass` 决定退出码 |
| `_archive/_arch_<offer>/` | fill | 归档证据（含 SKC 回读截图） |

**单写者约束**：`order.json` 是"当前单"共享文件，`run_order` 运行期间不得另起 `new_order --commit`，否则串单。

## 4. 关键闸门（写前阻断）

| 闸门 | 触发 | 结果 |
|---|---|---|
| 店铺闸门 | `shop` 不匹配 | `exit1` 阻断（人工确认后才可 `PUHUO_SKIP_SHOP_GATE`） |
| 类目闸门 | `catGates` 证据不足 | 阻断写入；判不出 → `CAT_UNKNOWN` → skip |
| 尺码闸门 | 整表缺失 | `route=skip` + 删草稿；缺列 → 派生并标注「估算」 |
| 选图闸门 | 缺 `picks_source.json` / 多色同图（md5 相同） | 执行层**直接拒绝上架** |
| 上传闸门 | 每色 count 不符 / all≠true / 残留占位图 | 不归档，重传 |

## 5. 退出码语义

| 码 | 含义 | 处理 |
|---|---|---|
| `0` | 成功 | 归档 + 交付 |
| `1` | 阻断（BLOCK） | 停下问人，不重试 |
| `2` | 主动跳过（SKIP） | 记 skipOffers，按规则删/留草稿 |
| `3/4/5` | 抓取阶段异常 | 读 `runbook-grab.md` 对应分支 |

## 6. 为什么中间态全部落盘

- 断点续跑：`--from=<step>` / `--only=a,b,c`，不必从头再来。
- 归因：失败时能定位到"哪一步、哪个字段、哪个值"。
- 审计：提交前 `audit` 以在线表为唯一真值源交叉核对编辑页，任一 FAIL 就停。
