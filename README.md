# Adventureretail Walmart Ops Agent（v1.0 完整运营）

**Walmart 运营官** —— 美国 Walmart Marketplace 渠道的**完整运营 Agent**。
= **Adventureretail Agent 标准底座** + `walmart-ops` v1.0 技能 + Walmart 渠道事实。

| 项 | 值 |
|---|---|
| 底座 | `Hdhaidong/adventureretail-agent`（无业务 · 原生自研 agent） |
| 技能 | `walmart-ops` **v1.0**（21 模块完整运营） |
| 业务事实源 | `Hdhaidong/adventureretail-skills` |
| 渠道特性 | 官方中文招商 · 无月租无入驻费 · 佣金分档 · 官方声明无第三方代招商 |

## 本仓内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | Walmart 运营官 v1.0（角色/21 模块索引/契约/流程/已核验事实/红线） |
| `templates/modules.md` | **21 模块完整 SOP**（目标 → 输入 → 步骤 → 输出模板 → 检查清单 → 禁止） |
| `channels/walmart.md` | Walmart 渠道事实（底稿 2026-10-03；未在线复核） |
| `examples/e2e-walmart-pack.md` | 端到端样例（demo supplier → 佣金分档定价上市包 + 人工执行清单） |
| `pack.json` / `VERSION` | 1.0.0 |

## 21 模块（全运营）

A 策略与账户：渠道策略 · 账户管理 · IT 集成 · 店铺管理
B 上架与内容：上架（批量上架）· 优化本地化 · 内容素材 · 品牌页 · 品牌与知识产权 · 品牌审核
C 履约：WFS（Walmart Fulfillment Services）
D 日常运营：库存 · 订单 · 退货退款 · 客服 · 卖家支持 · 促销
E 增长：价格分析（佣金分档）· 渠道广告（Walmart Connect）· 大促提报
F 报表：销售与库存报表

## 已核验 Walmart 事实（底稿 2026-10-03）

- 3P Marketplace（中国公司可入驻）· 官方中文招商 `walmartmarketplace.cn` · 内地/香港企业执照、非个体工商户 · 无月租无入驻费
- 佣金：工具五金 15% / 基础电动 12% / 服装分层 5-10-15%
- 跨境履约能力为硬要求；WFS 费率与入仓规则 ⬜
- 2026 大促 6/22–28；黑五 11-27 / 网一 11-30；广告 Walmart Connect
- **官方声明无第三方代招商**（红线）

## 数据缺口（⬜）

WFS 费率与入仓规则 / Listing 关键词工具 / 新卖家考核期政策 / 内容与品牌页机制 / 大促提报入口与截止 / 卖家大会日历。

## 红线

半自动（不注册/不进 Seller Center/不投放/不持凭据，后台操作写人工执行清单）；**无第三方代招商**——禁止「保进 Walmart / 官方关系」话术，只做入驻材料辅助；数据纪律（来源+核验日期+UNVERIFIED 显式）；不宣称已上线；写边界仅工作区 markdown。

**公开发布 · 可自行下载 · 未签名（无代码签名证书）**

## 数据抓取（2026-12-15）

- 链接清单：`data/links.walmart-marketplace.csv`（candidate，需人工核实）
- 抓取：`powershell -ExecutionPolicy Bypass -File scripts\fetch-links.ps1 -Keyword "xxx"` → `data\snapshots\<日期>\` + `status.csv`（公开页、低频、无登录、无凭据）
