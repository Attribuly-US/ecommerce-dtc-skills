[English](./README.md) | **简体中文** | [日本語](./README.ja.md)

# Attribuly 电商营销分析 Skills

一套开源 AI skills，使用 [Attribuly](https://attribuly.com/) 归因数据分析 Shopify 和 WooCommerce 店铺的营销表现。可在 Claude Code、Codex、Cursor、ChatGPT 或 OpenClaw 中使用，用来生成周报、排查 ROAS 变化原因、判断预算该往哪里调。

Attribuly 是面向 Shopify 品牌的访客识别与弃购挽回平台，并内置营销归因功能。本仓库对应其中的归因部分。

![AI agent 生成营销周报](assets/weekly-report-workflow.gif)

## 可以问什么

| 问题 | Skill |
| :--- | :--- |
| 上周表现如何？ | [`weekly-marketing-performance`](references/weekly-marketing-performance.md) |
| 今天的数据有异常吗？ | [`daily-marketing-pulse`](references/daily-marketing-pulse.md) |
| Google Ads 的 ROAS 为什么下降？ | [`google-ads-performance`](references/google-ads-performance.md) |
| 哪些 Meta 广告系列有效？ | [`meta-ads-performance`](references/meta-ads-performance.md) |
| Meta 和 Shopify 的数据为什么对不上？ | [`attribution-discrepancy`](references/attribution-discrepancy.md) |
| 预算应该往哪里调？ | [`budget-optimization`](references/budget-optimization.md) |
| 受众有没有重叠？ | [`audience-optimization`](references/audience-optimization.md) |
| tCPA 或 tROAS 目标设得合理吗？ | [`bid-strategy-optimization`](references/bid-strategy-optimization.md) |
| 用户在哪一步流失？ | [`funnel-analysis`](references/funnel-analysis.md) |
| 是落地页的问题，还是流量的问题？ | [`landing-page-analysis`](references/landing-page-analysis.md) |
| 哪些 Google 素材该换了？ | [`google-creative-analysis`](references/google-creative-analysis.md) |
| Meta 广告素材疲劳了吗？ | [`meta-creative-analysis`](references/meta-creative-analysis.md) |

## 输出示例

> 以下为虚构数据，并非来自真实店铺。实际格式因 agent 和模型而异。

**提问：** `上周表现如何？`

| 渠道 | 花费 | 归因收入 | ROAS | 前一周 ROAS | 新客 ROAS |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Google Ads | $4,000 | $14,000 | 3.50 | 3.45 | 1.20 |
| Meta Ads | $6,000 | $12,000 | 2.00 | 2.70 | 1.40 |
| **合计** | **$10,000** | **$26,000** | **2.60** | **3.00** | **1.32** |

**结论：** 花费持平，总 ROAS 下降 13%。下降来自 Meta，Google 基本稳定。

**下一步：** 先按广告系列检查 Meta 的点击率和转化率，再决定是否调整预算。Google 的 ROAS 更高，但每花 1 美元，Meta 带来的新客收入仍然更多。

## 使用前准备

你需要：

- Attribuly **Enterprise** 套餐或其 7 天免费试用，两者都包含 API 和 MCP 权限
- 已接入 Attribuly 的 Shopify 或 WooCommerce 店铺
- Attribuly API key，可在 **Settings → API Keys** 中获取
- 能读取文件并发送 API 请求的 AI agent

这些 skills 采用 Apache 2.0 许可证，可免费使用，但它们依赖的 Attribuly API 仅限 Enterprise 套餐。你可以先通过 [7 天 Enterprise 试用](https://attribuly.com/pricing/)体验。

**只想用提问的方式查数据？** [Attribuly MCP server](https://attribuly.com/product/mcp/) 可通过 OAuth 连接 ChatGPT、Codex 和 Claude，不需要 API key，但同样需要 Enterprise。如果还需要成套的分析步骤和决策规则，再使用本仓库。

## 快速开始

### Claude Code、Codex、Cursor 等 agent

1. 克隆仓库。

   ```bash
   git clone https://github.com/Attribuly-US/ecommerce-dtc-skills.git
   cd ecommerce-dtc-skills
   ```

2. 把 API key 设为环境变量。不要把它粘贴到对话里，也不要提交到代码仓库。

   ```bash
   export ATTRIBULY_API_KEY="your_api_key"
   ```

   Windows PowerShell：

   ```powershell
   $env:ATTRIBULY_API_KEY = "your_api_key"
   ```

3. 在该文件夹中启动 agent，然后输入：

   ```text
   读取 SKILL.md，为我的店铺生成营销周报。
   ```

<details>
<summary><strong>ChatGPT（自定义 GPT）</strong></summary>

1. 把 `references/` 中的 Markdown 文件上传为 Knowledge。
2. 把 `SKILL.md` 的内容填入 GPT 的 Instructions。如果超出长度限制，就把 `SKILL.md` 也上传为 Knowledge，并要求 GPT 按它执行。
3. 根据 `references/` 中的 Attribuly API 端点创建 Action，并把 API key 保存在 Action 的认证设置中。

请将该 GPT 设为私有。能使用它的人，都可能查到你的店铺数据。

</details>

<details>
<summary><strong>OpenClaw</strong></summary>

1. 从 [ClawHub](https://clawhub.ai/alexchulee/skills/attribuly) 安装 skill。
2. 设置 API key 并重启 gateway。

   ```bash
   openclaw config set skills.entries.attribuly-dtc-analyst.env.ATTRIBULY_API_KEY "your_api_key"
   openclaw gateway restart
   ```

</details>

不想自己部署？可以了解由 Attribuly 托管的 [AllyClaw](https://attribuly.com/product/allyclaw/)，目前需要加入候补名单。

## 工作原理

1. Agent 读取 `SKILL.md`，选出与问题匹配的 skill。
2. 向 Attribuly API 请求所需指标。
3. 按该 skill 参考文件中的检查项和决策规则进行分析。
4. 给出结论和建议，由你审核。

这些 skills 还支持以只读方式连接 [MySQL](data-sources/mysql-database-connector.md) 和 [ClickHouse](data-sources/clickhouse-database-connector.md)，可按需启用。

### 定时报告

这些 skills 不会自动运行。如需自动化，请使用 agent 自带的定时功能或 cron 任务。可以从以下设置开始：

| 时间或条件 | Skill |
| :--- | :--- |
| 每周一 9:00 | `weekly-marketing-performance` |
| 每天 9:00 | `daily-marketing-pulse` |
| ROAS 下降超过 20% | 先用 `weekly-marketing-performance`，再分析受影响的渠道 |
| 转化率下降超过 15% | `funnel-analysis` |
| 点击率下降超过 15% | `google-creative-analysis` 或 `meta-creative-analysis` |
| 花费超出预算 30% 以上 | `budget-optimization` |

## 对比平台 ROAS 与 Attribuly ROAS

广告平台和 Attribuly 分配订单功劳的方式不同，因此 ROAS 经常不一致。这些 skills 把差异当作排查线索：

| 平台 ROAS | Attribuly ROAS | 可能的含义 | 建议 |
| :--- | :--- | :--- | :--- |
| 低于 1.5 | 高于 2.5 | 平台可能低估了该广告系列 | 先别暂停，检查它在用户旅程早期的作用 |
| 高于 3.0 | 低于 1.5 | 平台可能高估了自己的贡献，常见于品牌词或再营销广告 | 暂不加预算，先做增量测试 |
| 高于 2.5 | 高于 2.5 | 两边都显示表现良好 | 考虑逐步增加预算 |
| 低于 1.0 | 低于 1.0 | 两边都显示表现不佳 | 减少花费，或更换素材、受众 |

以上阈值为默认值，请根据你的利润率和盈亏平衡 ROAS 调整。

## 指标说明

| 指标 | 定义 |
| :--- | :--- |
| ROAS | 归因收入 ÷ 广告花费 |
| 新客 ROAS（ncROAS） | 来自新客的归因收入 ÷ 广告花费 |
| MER | 总收入 ÷ 总营销花费 |
| CPA | 广告花费 ÷ 转化数 |
| 转化率（CVR） | 转化数 ÷ 点击数 |
| LTV | 总销售额 ÷ 去重客户数 |
| 净利润 | 销售额 − 运费 − 广告花费 − 商品成本 − 税费 − 手续费 |

## API 默认设置

| 设置 | 默认值 |
| :--- | :--- |
| Base URL | `https://data.api.attribuly.com` |
| 认证方式 | `ApiKey` 请求头 |
| API 版本 | `v2-4-2` |
| 归因模型 | `linear` |
| 转化目标 | `purchase` |
| 每页条数 | `100` |

端点和速率限制请查看[开发者文档](https://developer.attribuly.com/)。

## 数据与隐私

- 这些 skills 只是文本文件，本身不收集数据。
- Agent 会从 Attribuly 获取数据，再交给你使用的 AI 模型处理。除非模型在本地运行，否则**你的指标数据会发送给模型提供商**。使用前请先查看对方的数据政策。
- 如需连接数据库，请使用只读账号，并且只开放 skills 需要的表。

## 局限

- **归因不等于增量。** 归因只是分配订单功劳，不能证明订单由广告带来。涉及大额预算时，请做 holdout 或分地区测试。
- **结果取决于配置质量。** UTM 缺失、追踪漏洞或商品成本不完整，都会影响 ROAS 和利润数据。
- **AI agent 会出错。** 调整预算前，请在 Attribuly 后台核对关键数字。
- **暂无 TikTok Ads 专用 skill。**

## 常见问题

### 为什么 Meta 报告的收入比 Shopify 归因给它的多？

Meta 和 Shopify 使用不同的归因窗口和规则。Meta 除了点击，也可以把看过广告后的购买计入，而其他工具可能把同一笔订单归给别的渠道。追踪漏洞和重复事件也会拉大差距。`attribution-discrepancy` skill 会逐项排查这些原因。

### 没有 Attribuly Enterprise 套餐能用吗？

你可以阅读和改写其中的分析逻辑，但要按原样运行，需要使用 Attribuly API，而 API 仅限 Enterprise。7 天 Enterprise 试用包含 API 权限。

### 支持 WooCommerce 吗？

支持，详见 [WooCommerce 集成](https://attribuly.com/integrations/woocommerce/)。

### 它会改动我的广告吗？

这些 skills 只用于分析数据和提出建议。不过，agent 实际能做什么，还取决于你连接的其他工具，请检查它的权限。

## 路线图

`tiktok-ads-performance` · `creative-fatigue-detector` · `product-performance` · `customer-journey-analysis` · `ltv-analysis`

## 相关仓库

| 仓库 | 用途 | Attribuly 账号 |
| :--- | :--- | :--- |
| [`ecom-attribution-skills`](https://github.com/Attribuly-US/ecom-attribution-skills) | 用自己导出的数据核对归因报告、检查 Pixel 与 Conversions API 去重、衡量增量效果 | 不需要 |
| [`ecom-seo-geo-skills`](https://github.com/Attribuly-US/ecom-seo-geo-skills) | 审查电商 SEO、跟踪 AI 搜索可见度、对比竞品政策 | 不需要 |
| [`attribuly-setup`](https://github.com/Attribuly-US/attribuly-setup) | 在 AI 助手引导下配置 Attribuly | 需要 |

## 帮助与贡献

- **配置 Attribuly：** [attribuly-setup](https://github.com/Attribuly-US/attribuly-setup)
- **产品帮助：** [Attribuly 支持中心](https://support.attribuly.com/en/)
- **问题与建议：** [提交 issue](https://github.com/Attribuly-US/ecommerce-dtc-skills/issues)，请勿包含 API key 或店铺数据。

## 许可证

[Apache 2.0](LICENSE)
