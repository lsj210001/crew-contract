# Crew Contract

**安装一支 Grok Bot 团队很容易。让它交得出合格件很难。**

Crew Contract 是给 Grok Bot 团队用的薄协议：7 个必填字段、4 个专职角色、制品必须落在 Notion / GitHub、交接必须带走 URL、预算用完就停。它不是又一个 Agent 框架，也不是花名册目录。

附带一支可安装的认证队：**Signal Crew**（每日 X + Web 情报简报）。

- 规范版本：`0.1.0` · 2026-08-29
- 合同正文：[CONTRACT.md](CONTRACT.md)
- 反模式：[ANTI_PATTERNS.md](ANTI_PATTERNS.md)
- Signal Crew 安装词：[crews/signal-crew/INSTALL.md](crews/signal-crew/INSTALL.md)
- Notion 四库：[notion/SCHEMA.md](notion/SCHEMA.md)

> 非 xAI 官方项目。Grok Bot 在 2026-08 仍是 beta：共用云电脑、配额烧得快、线程偏长。本协议把这些写成约束。

---

## 10 分钟上手

1. 按 [notion/SETUP.md](notion/SETUP.md) 建四个库：`Crews` `Missions` `Artifacts` `Handoffs`。
2. 打开 Grok Bot，把 [crews/signal-crew/INSTALL.md](crews/signal-crew/INSTALL.md) 里「中文 · 全量安装」整段贴进去。
3. 确认正好 4 个 Bot + 群频道 `Signal Crew`。
4. 把四个 Notion 库链接发到频道。
5. 把 [crews/signal-crew/FIRST_MISSION.md](crews/signal-crew/FIRST_MISSION.md) 发给 **Signal Chief**（换成当天日期）。
6. 人类只在 Reviewer 把 Mission 标成 `accepted` 之后，决定发不发。

没有 Notion 也可以先跑：Bot 必须把制品写成完整 Markdown，并在顶部标明 `PENDING NOTION`。

---

## 仓库地图

```
CONTRACT.md                 七字段 + 状态机（人读）
ANTI_PATTERNS.md            禁令
schema/                     JSON Schema（机读）
roles/                      Chief / Research / Execution / Reviewer
protocols/                  交接、验收、配额、闸门
crews/signal-crew/          旗舰队：安装词、第 0 期、DoD、简报模板
notion/                     四库字段、视图、建库步骤
templates/                  Mission 卡、Handoff 包
examples/                   填好的合同样例
```

---

## 七字段（缩略）

| 字段 | 一句话 |
|---|---|
| Outcome | 团队拥有的结果，不是「帮我看看」 |
| Inputs | 允许的源和工具；没写的就是禁止 |
| Output | 制品路径，聊天摘要不算 |
| Frequency | once / daily / weekly / on_demand + 时区 |
| Definition of Done | 可勾选谓词，见各 Crew 的 `dod.md` |
| Human gates | 发帖、发信、动钱、合并 main 默认关 |
| Token budget | 整数 unit，用完停，禁止静默降质 |

状态：`draft → ready → running → review → accepted`，旁路 `rejected`（最多 2 轮）与 `blocked`。

---

## 为什么不是花名册库

2026-08-28 xAI 已上线 Bot 模板分享；社区已有可粘贴花名册。那些解决「怎么装队」。本仓库解决「装完以后凭什么算干完」。

Signal Crew 是验收层的狗粮：连续交不出 5 天带来源的简报，就不要对外宣传这套协议。

---

## 许可

MIT。Grok / Grok Bot 是 xAI / SpaceXAI 的商标，本仓库未获官方背书。
