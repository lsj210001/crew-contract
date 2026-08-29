# Crew Contract v0.1

> 安装一支 Grok Bot 团队很容易。让它交得出**合格件**很难。
> 本文件是那一层「劳动法」：没有填完这 7 个字段，不准开工。

- 规范版本：`0.1.0`
- 状态：可执行草稿（draft，面向 Grok Bot beta / Notion / GitHub）
- 适用编制：1 名人类负责人 + 最多 4 名专职 Bot（Chief / Research / Execution / Reviewer）
- 机器可读副本：[`schema/mission.schema.json`](schema/mission.schema.json)

---

## 0. 一条总则

一支 Crew 拥有的是**结果**，不是聊天窗口。

- 任务的完成态是一份落在 Notion 或 GitHub 里的 **Artifact**，外加 Reviewer 按 Definition of Done 勾过的清单。
- 聊天记录只是过程，不能当交付。
- 没有合同的请求，Chief 必须先写成合同，人类签字（或明确「按默认合同执行」）后才能分派。

---

## 1. 七字段（必填）

每条 Mission 必须包含以下字段。缺任何一个，状态只能是 `draft`，不能进入 `running`。

### 1. Outcome（结果）

团队从头到尾拥有的、可验收的结果。禁止用动词开头的模糊句。

| 不合格 | 合格 |
|---|---|
| 帮我研究一下 AI Agent | 产出一份过去 24 小时 AI Agent / Grok Bot 生态的 5 条简报，可直接发布 |
| 写点内容 | 3 条 ≤1500 字符的 X 草稿 + 1 张信息卡，主题绑定当日简报 |

写法模板：

```text
在 <截止时间> 之前，留下 <制品类型>，使 <使用者> 可以 <具体动作>，且满足第 5 节 DoD。
```

### 2. Inputs（输入边界）

允许使用的来源、账号、工具、文件。写「允许」同时也等于写「禁止之外的一切」。

必须列出：

- 数据源（例：X search、Web search、指定 Notion 库、指定 GitHub 仓库）
- 工具（例：Imagine、Voice、浏览器、Gmail——默认关闭外发）
- 已有制品（昨日简报、品牌语气文件、禁止清单）
- 明确排除项（竞品付费墙、未验证的 Telegram 群、私人私信）

### 3. Output（制品）

必须留下的对象，用路径而不是形容词。

最低要求：

- 1 个 Notion 页或 1 个 GitHub 文件（主制品）
- 主制品里包含「来源表」
- 若有衍生件（图、语音、X 草稿），每件都要作为独立 Artifact 行，并回链到主制品

禁止把「一段聊天摘要」当作 Output。

### 4. Frequency（频率与触发）

一次 / 每日 / 每周，以及谁触发。

| 值 | 含义 |
|---|---|
| `once` | 人类发合同即跑，跑完关闭 |
| `daily` | 每个指定时区的时刻开跑，例 `08:00 Asia/Tokyo` |
| `weekly` | 指定星期 + 时刻 |
| `on_demand` | 只在人类 @Chief 且附合同 ID 时开跑 |

触发器写清楚：Grok Automations / 人类手动 / 上游 Mission 完成。

### 5. Definition of Done（验收条款）

可勾选的清单，不是口号。每条必须能被 Reviewer 判真/假。

通用底线（所有 Crew 默认继承，可追加不可删）：

1. 主制品已写入约定的 Notion 库或 GitHub 路径。
2. 每条事实主张都有来源 URL + 发布/抓取时间。
3. 重复条目已合并；过时条目已删除或标 `stale`。
4. 未使用的猜测已标 `unverified`，不得写成确定语气。
5. 字数 / 条数 / 时限符合合同。
6. Reviewer 已在 Artifact 页勾选 DoD，状态改为 `accepted` 或 `rejected`。
7. 实际消耗配额已回写到 Mission 卡的 `tokens_used`（估也可以，但必须写）。

Signal Crew 的专用 DoD 见 [`crews/signal-crew/dod.md`](crews/signal-crew/dod.md)。

### 6. Human gates（人类闸门）

哪些动作禁止 Bot 自动执行。默认闸门（不可关闭，除非人类在合同里显式覆盖）：

- 对外发送：X 发帖、邮件、Slack/微信群消息
- 金钱与凭证：付款、转账、修改账单、导出密码、创建新的登录态给第三方
- 代码落地：合并 PR、推到 `main`、删除仓库、改生产配置
- 身份：以人类名义签署、承诺日期或报价
- 新 Bot：创建或删除队友，必须人类确认

闸门触发时 Bot 的唯一合法动作是：把草稿和风险写进 Artifact，状态改 `blocked`，@ 人类。

### 7. Token budget（配额预算）

这次 Mission 允许烧掉的上限。写数字，不写「尽量省」。

建议单位（Grok Bot beta 期间用相对单位，避免假装我们能读到精确 token）：

- `budget_units`：整数，1 unit ≈ 「一次完整工具循环」（搜索 + 阅读 + 写入）
- Signal Crew 日更默认：`12`
- 超预算：立刻停，写 `blocked / over_budget`，附已完成部分和还缺什么

同时写 `context_policy`：

- `fresh_mission_fresh_digest`：每个新 Mission 先写 20 行纪要，禁止从月前的闲聊里「接着说」
- 禁止把多个不相关 Mission 塞进同一个无限线程

---

## 2. 状态机

```
draft → ready → running → review → accepted
                              ↘ rejected → running   (打回，最多 2 轮)
                              ↘ blocked              (闸门 / 预算 / 电脑故障)
ready → cancelled
```

| 状态 | 谁可以转入 | 条件 |
|---|---|
| `draft` | 任何人 | 字段不齐 |
| `ready` | Chief 或人类 | 7 字段齐全 |
| `running` | Chief | 已分派 Owner |
| `review` | Execution | 主制品路径已存在 |
| `accepted` | Reviewer | DoD 全勾 |
| `rejected` | Reviewer | 写明缺哪几条 DoD，轮次 +1 |
| `blocked` | 任一 Bot | 闸门、预算、工具故障、共用电脑卡死 |
| `cancelled` | 人类 | 书面取消 |

打回超过 2 轮仍不通过：强制 `blocked`，交给人类，禁止 Bot 自行开第 3 轮。

---

## 3. 编制与所有权

默认 4 角色，禁止两个 Bot 对同一 Artifact 同时拥有写权限。

| 角色 | 拥有 | 不拥有 |
|---|---|
| **Chief** | Mission 卡、分派、状态机、预算看守 | 不写终稿、不编造事实 |
| **Research** | Evidence Pack（证据包） | 不写对外成稿、不发帖 |
| **Execution** | 主制品与衍生件 | 不改 DoD、不自称已验收 |
| **Reviewer** | DoD 勾选、接受/打回 | 不重写全文（可给补丁建议） |
| **Human** | 闸门后的对外动作、合同签字、新建 Bot | — |

详细规格：[`roles/`](roles/)。

---

## 4. 交接法（Handoff）

交接必须带走制品，禁止只丢一段聊天摘要。

合法交接包（Handoff Packet）最少含：

1. `mission_id`
2. `from_role` / `to_role`
3. `artifact_url`（Notion 页或 GitHub 文件）
4. `what_changed`（≤8 条子弹）
5. `open_questions`（没有就写 `none`）
6. `budget_spent` / `budget_left`
7. `next_action`（对方接到后的第一件具体事）

模板：[`templates/handoff-packet.md`](templates/handoff-packet.md)
协议：[`protocols/handoff.md`](protocols/handoff.md)

---

## 5. 失败时怎么做（Grok Bot beta 现实）

Grok Bot 在 2026-08 仍是 beta：共用一台云电脑、线程偏长、配额烧得快、电脑可能卡死导致全队停摆。合同把这些当成约束，而不是故障意外。

| 故障 | 合同动作 |
|---|---|
| 共用电脑卡住、全体 Bot 无响应 | Chief（或人类）把 Mission 标 `blocked / runtime_down`，不要重开平行任务 |
| 配额在中途耗尽 | 停。提交「部分制品 + 还缺清单」，禁止静默降质凑数 |
| 上下文过长、开始忘事 | 写新纪要页，开新 Mission 卡，把旧线程标 `archived` |
| 证据互相矛盾 | Research 必须并排列出，禁止私自挑边；由 Reviewer 或人类裁定 |
| 需要登录付费墙 / 私人账号 | `blocked / needs_credential`，等人类 |

---

## 6. 最小合法合同示例

见 [`examples/signal-crew-mission-2026-08-29.md`](examples/signal-crew-mission-2026-08-29.md)。

机器填写时用：

```yaml
id: sig-2026-08-29
crew: signal-crew
status: ready
outcome: "08:00 JST 前留下当日 5 条简报主制品，可供人类直接发布"
inputs:
  sources: [x_search, web_search]
  tools: [imagine, voice, notion]
  exclude: [private_dms, paywalled_without_access]
output:
  primary: "Notion/Artifacts/Signal Brief 2026-08-29"
  derivatives: ["x-drafts", "imagine-card", "voice-brief"]
frequency: { kind: daily, at: "08:00", tz: "Asia/Tokyo" }
dod_ref: crews/signal-crew/dod.md
human_gates: [publish_x, send_email, spend_money, merge_main]
budget_units: 12
context_policy: fresh_mission_fresh_digest
```

---

## 7. 版本与兼容

- 破坏性变更才升主版本（字段增删、默认闸门变化）。
- Crew 目录里的 `roster.yaml` 必须声明 `contract: "0.1"`。
- 不兼容的旧模板：Chief 拒绝安装，并指出要改哪一节。
