# dianxiaomi-puhuo-skill

> An AI **agent skill** for the *Dianxiaomi → Temu semi-managed* product-listing workflow: **grab → judge → fill → verify → archive**.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
![Node](https://img.shields.io/badge/node-%E2%89%A518-brightgreen.svg)

## December 29, 2026 update

The [updated skill](SKILL.md) covers semi-managed and fully managed single listings, Playwriter shop identity checks, semi-managed batch handoff, and scheduled publishing status checks. Running the commands requires a separately deployed listing engine. See the [handoff guide](references/delivery.md).

The rest of this README describes the original semi-managed workflow and its design. Use the updated skill for current browser bindings, modes, and commands.

## What this is

A **specification layer** that turns a human listing procedure into something an AI agent can execute safely — routing tables, hard gates, and written decision criteria. It is not a crawler bundle and not a SaaS product.

The expensive part of semi-managed listing is not typing speed; it is **mistakes that cost real money**: a wrong category tier, a missing size chart, SKC images attached to the wrong colour, or the same order uploaded twice.

The skill encodes three things:

| Layer | Purpose | Example |
|---|---|---|
| **Routing** (`SKILL.md`) | Read exactly one document per task, never the whole library | "continue listing" → read only `runbook-grab.md` |
| **Hard gates** | Block *before* writing, refuse when undecidable | category 29018 requires hood evidence; set 29046 requires two size charts; undecidable → `CAT_UNKNOWN` → `route=skip` |
| **Criteria** | Turn "gut feeling" into a reviewable decision card | base colour names only, sets first, dirty bundles take a single category |

## Pipeline

```mermaid
flowchart LR
    A[Draft in collection box] -->|grab| B[1688 evidence<br/>_recon_out.json]
    B --> C{judge<br/>category / size / colour / route}
    C -->|skip| X[Skip with evidence]
    C -->|single / set| D[fill]
    D --> E[SKC image crop + upload]
    E --> F[Hard upload verification<br/>3 images per colour, all=true]
    F -->|pass| G[Archive]
    G --> H[Human saves / publishes]
    F -->|fail| D
```

## Four hard boundaries

1. **Own shop only, S–2XL standard sizes only, never refresh the edit page, never save or publish without authorization.** The agent stops at "upload verification passed + archived".
2. **Single process, single browser task space.** Never two `fill` runs on one order; never restart immediately after a kill.
3. **Only judge finished state** — read results after the job reports `completed`, never mid-flight.
4. **Deliver and stop** — but a skipped order must always record the evidence: why skipped, whether the draft was deleted, what was scanned.

## Repository layout

```
SKILL.md          entry point: 30-second routing table, hard boundaries, delivery gate
references/       16 task-scoped documents (grab / judge / fill / repair / audit / data layer ...)
tools/            WPS AirScript client (standalone reusable, ~60KB)
docs/             architecture, data flow, state machine
examples/         choices.sample.json, decisions.sample.json, sku_seq.sample.json
```

> **Scope note**: this repository is the **skill layer** (spec, criteria, gates) plus the AirScript client.
> The execution layer (`puhuo.mjs`, `engine/_grab`, `engine/_fill`) is a private business project and is **not included**.
> Commands quoted in `references` describe *procedure semantics*, not runnable scripts from this repo.

## Quick start

1. Windows 10/11, Node.js ≥ 18, Chrome, a Dianxiaomi account with a Temu semi-managed store, drafts already collected from 1688.
2. Clone into your agent's skills directory and load the `dianxiaomi-puhuo` skill.
3. Replace the placeholders with your own paths: `$PUHUO_HOME`, `$CHROME_EGO_HOME`, `$BROWSER_GATE_HOME`.
4. Runtime env vars used by the execution layer: `BROWSER_BACKEND`, `EGO_BIN`, `PY_BIN`, `NODE_BIN`, `PUHUO_SPACE_ID`, `PUHUO_SKIP_SHOP_GATE`.

## Why a skill instead of a script

- **Context economy** — listing has enough detail to fill a book, but one task needs one page. Routing keeps long sessions from burning context.
- **Attributable failure** — every exit code carries meaning (`exit2` intentional skip, `exit1` blocked, `CAT_UNKNOWN` undecidable). A skip must leave evidence.
- **Auditable decisions** — the verdict is written to `decisions.json` (`category.action`) and validated by `assertCategoryGate` before any write.
- **Human handoff** — every intermediate state lands as JSON/Markdown, so a person can see exactly where the agent stopped.

## Redaction

Derived from a real production workflow. Before publishing: absolute local paths → placeholders, shop name → `<your shop>`, internal edit ids → `<example id>`, 12 legacy `*.bak_*` files and `references/_old` dropped. **No token, cookie, password or account data is included.**

## Compliance

For automation of your **own** store, following platform rules. No captcha bypass, no risk-control evasion. Save / publish / payment actions are always performed by a human. MIT licensed.
