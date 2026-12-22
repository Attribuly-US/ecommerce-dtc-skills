**English** | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

# Attribuly Ecommerce Marketing Skills

Open-source AI skills that analyze Shopify and WooCommerce marketing performance using [Attribuly](https://attribuly.com/) attribution data. Use them with Claude Code, Codex, Cursor, ChatGPT or OpenClaw to produce weekly reports, find out why ROAS changed, and decide where to move budget.

Attribuly is a visitor identification and abandoned cart recovery platform for Shopify brands, with built-in marketing attribution. This repository covers the attribution side.

![An AI agent producing a weekly marketing report](assets/weekly-report-workflow.gif)

## What you can ask

| Question | Skill |
| :--- | :--- |
| How did we do last week? | [`weekly-marketing-performance`](references/weekly-marketing-performance.md) |
| Is anything off today? | [`daily-marketing-pulse`](references/daily-marketing-pulse.md) |
| Why did Google Ads ROAS drop? | [`google-ads-performance`](references/google-ads-performance.md) |
| Which Meta campaigns are working? | [`meta-ads-performance`](references/meta-ads-performance.md) |
| Why don't Meta and Shopify numbers match? | [`attribution-discrepancy`](references/attribution-discrepancy.md) |
| Where should I shift spend? | [`budget-optimization`](references/budget-optimization.md) |
| Are my audiences overlapping? | [`audience-optimization`](references/audience-optimization.md) |
| Are my tCPA or tROAS targets right? | [`bid-strategy-optimization`](references/bid-strategy-optimization.md) |
| Where are shoppers dropping off? | [`funnel-analysis`](references/funnel-analysis.md) |
| Is the landing page or the traffic the problem? | [`landing-page-analysis`](references/landing-page-analysis.md) |
| Which Google creatives need replacing? | [`google-creative-analysis`](references/google-creative-analysis.md) |
| Are my Meta ads fatigued? | [`meta-creative-analysis`](references/meta-creative-analysis.md) |

## Example output

> Illustrative data, not from a real store. The format varies by agent and model.

**Prompt:** `How did we do last week?`

| Channel | Spend | Attributed revenue | ROAS | ROAS, prior week | New customer ROAS |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Google Ads | $4,000 | $14,000 | 3.50 | 3.45 | 1.20 |
| Meta Ads | $6,000 | $12,000 | 2.00 | 2.70 | 1.40 |
| **Total** | **$10,000** | **$26,000** | **2.60** | **3.00** | **1.32** |

**Finding:** Total ROAS fell 13% on flat spend. Meta accounts for the drop, while Google held steady.

**Next step:** Check Meta click-through and conversion rates by campaign before moving budget. Google has the higher ROAS, but Meta still brings in more new customer revenue per dollar.

## Before you start

You need:

- An Attribuly **Enterprise** plan or its 7-day free trial, both of which include API and MCP access
- A Shopify or WooCommerce store connected to Attribuly
- An Attribuly API key, found under **Settings → API Keys**
- An AI agent that can read files and make API requests

The skills are free under Apache 2.0, but the Attribuly API they rely on is only available on the Enterprise plan. You can try it with the [7-day Enterprise trial](https://attribuly.com/pricing/).

**Just want to ask questions about your data?** The [Attribuly MCP server](https://attribuly.com/product/mcp/) connects ChatGPT, Codex and Claude through OAuth, with no API key. It also requires Enterprise. Use this repository when you also want the analysis steps and decision rules.

## Quick start

### Claude Code, Codex, Cursor and similar agents

1. Clone the repository.

   ```bash
   git clone https://github.com/Attribuly-US/ecommerce-dtc-skills.git
   cd ecommerce-dtc-skills
   ```

2. Set your API key as an environment variable. Don't paste it into a chat or commit it.

   ```bash
   export ATTRIBULY_API_KEY="your_api_key"
   ```

   In Windows PowerShell:

   ```powershell
   $env:ATTRIBULY_API_KEY = "your_api_key"
   ```

3. Start your agent in this folder and ask:

   ```text
   Read SKILL.md and generate a weekly marketing report for my store.
   ```

<details>
<summary><strong>ChatGPT (custom GPT)</strong></summary>

1. Upload the Markdown files in `references/` as Knowledge.
2. Add the instructions from `SKILL.md` to the GPT's Instructions. If they exceed the length limit, upload `SKILL.md` as Knowledge and tell the GPT to follow it.
3. Create an Action for the Attribuly API endpoints described in `references/`, and store your API key in the Action's authentication settings.

Keep the GPT private. Anyone who can use it may be able to query your store data.

</details>

<details>
<summary><strong>OpenClaw</strong></summary>

1. Install the skill from [ClawHub](https://clawhub.ai/alexchulee/skills/attribuly).
2. Set your API key and restart the gateway.

   ```bash
   openclaw config set skills.entries.attribuly-dtc-analyst.env.ATTRIBULY_API_KEY "your_api_key"
   openclaw gateway restart
   ```

</details>

Prefer not to run it yourself? [AllyClaw](https://attribuly.com/product/allyclaw/) is the version hosted by Attribuly. Access is currently through a waitlist.

## How it works

1. Your agent reads `SKILL.md` and picks the skill that matches your question.
2. It requests the metrics it needs from the Attribuly API.
3. It applies the checks and decision rules in that skill's reference file.
4. It returns findings and recommendations for you to review.

The skills also support optional read-only connections to [MySQL](data-sources/mysql-database-connector.md) and [ClickHouse](data-sources/clickhouse-database-connector.md).

### Scheduled reports

The skills don't run on their own. To automate them, use your agent's scheduler or a cron job. Useful starting points:

| When | Skill |
| :--- | :--- |
| Every Monday, 9:00 | `weekly-marketing-performance` |
| Every day, 9:00 | `daily-marketing-pulse` |
| ROAS falls more than 20% | `weekly-marketing-performance`, then the affected channel |
| Conversion rate falls more than 15% | `funnel-analysis` |
| Click-through rate falls more than 15% | `google-creative-analysis` or `meta-creative-analysis` |
| Spend runs more than 30% over budget | `budget-optimization` |

## Comparing platform and Attribuly ROAS

Ad platforms and Attribuly credit orders differently, so their ROAS figures often disagree. The skills use the gap as a prompt for investigation:

| Platform ROAS | Attribuly ROAS | What it may mean | What to do |
| :--- | :--- | :--- | :--- |
| Below 1.5 | Above 2.5 | The platform may undervalue the campaign | Don't pause it yet. Check its role early in the customer journey |
| Above 3.0 | Below 1.5 | The platform may be over-crediting itself, often on brand or retargeting campaigns | Hold the budget and test incrementality |
| Above 2.5 | Above 2.5 | Both sources agree it performs well | Consider raising the budget in steps |
| Below 1.0 | Below 1.0 | Both sources agree it performs poorly | Reduce spend, or change the creative or audience |

These thresholds are defaults. Adjust them to your margins and break-even ROAS.

## Metrics

| Metric | Definition |
| :--- | :--- |
| ROAS | Attributed revenue ÷ ad spend |
| New customer ROAS (ncROAS) | Attributed revenue from new customers ÷ ad spend |
| MER | Total revenue ÷ total marketing spend |
| CPA | Ad spend ÷ conversions |
| Conversion rate (CVR) | Conversions ÷ clicks |
| LTV | Total sales ÷ unique customers |
| Net profit | Sales − shipping − ad spend − cost of goods − taxes − fees |

## API defaults

| Setting | Default |
| :--- | :--- |
| Base URL | `https://data.api.attribuly.com` |
| Authentication | `ApiKey` request header |
| API version | `v2-4-2` |
| Attribution model | `linear` |
| Conversion goal | `purchase` |
| Page size | `100` |

See the [developer documentation](https://developer.attribuly.com/) for endpoints and rate limits.

## Data and privacy

- The skills are text files. They don't collect data themselves.
- Your agent requests data from Attribuly and passes the results to the AI model you use. Unless that model runs locally, **your metrics are sent to its provider**. Check the provider's data policy first.
- If you connect a database, use a read-only account limited to the tables the skills need.

## Limitations

- **Attribution is not incrementality.** It assigns credit for orders but doesn't prove an ad caused them. Use holdout or geo tests for large budget decisions.
- **Results depend on setup.** Missing UTMs, tracking gaps or product costs will affect ROAS and profit figures.
- **AI agents make mistakes.** Check key numbers in your Attribuly dashboard before changing budgets.
- **TikTok Ads has no dedicated skill yet.**

## FAQ

### Why does Meta report more revenue than Shopify attributes to it?

Meta and Shopify use different attribution windows and rules. Meta can count purchases after an ad view as well as a click, while other tools may credit the same order to another channel. Tracking gaps and duplicate events can widen the difference. The `attribution-discrepancy` skill works through these causes.

### Can I use this without an Attribuly Enterprise plan?

You can read and adapt the analysis logic, but the skills need the Attribuly API to work as written, and API access requires Enterprise. The 7-day Enterprise trial includes it.

### Does it work with WooCommerce?

Yes. See the [WooCommerce integration](https://attribuly.com/integrations/woocommerce/).

### Will it change my ad campaigns?

The skills are written to analyze data and make recommendations. What your agent can do also depends on the other tools you've connected, so review its permissions.

## Roadmap

`tiktok-ads-performance` · `creative-fatigue-detector` · `product-performance` · `customer-journey-analysis` · `ltv-analysis`

## Related repositories

| Repository | Use it to | Attribuly account |
| :--- | :--- | :--- |
| [`ecom-attribution-skills`](https://github.com/Attribuly-US/ecom-attribution-skills) | Reconcile attribution reports, check pixel and Conversions API deduplication, and measure incrementality from your own data exports | Not needed |
| [`ecom-seo-geo-skills`](https://github.com/Attribuly-US/ecom-seo-geo-skills) | Audit ecommerce SEO, track AI search visibility and compare competitor policies | Not needed |
| [`attribuly-setup`](https://github.com/Attribuly-US/attribuly-setup) | Set up Attribuly with help from an AI assistant | Required |

## Help and contributing

- **Setting up Attribuly:** [attribuly-setup](https://github.com/Attribuly-US/attribuly-setup)
- **Product help:** [Attribuly support](https://support.attribuly.com/en/)
- **Bugs and ideas:** [open an issue](https://github.com/Attribuly-US/ecommerce-dtc-skills/issues). Don't include API keys or store data.

## License

[Apache 2.0](LICENSE)
