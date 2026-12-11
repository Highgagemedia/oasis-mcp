# Oasis MCP Server (`io.oasisapp/oasis`)

**Official Model Context Protocol (MCP) server for [Oasis](https://oasisapp.io) — live net profit, deduplicated multi-touch attribution, ad creative analytics, and interactive charts for Shopify brands.**

Connect **Claude**, **ChatGPT**, **Claude Code**, **Cursor**, **Windsurf**, or **Codex** directly to your live Shopify store, Meta Ads, Google Ads, TikTok Ads, Klaviyo, Omnisend, Loop Subscriptions, and Seal Subscriptions data—**strictly read-only**, using your existing Oasis login via OAuth 2.1, with **zero customer PII exposed**.

- **Remote MCP URL:** `https://dashboard.oasisapp.io/mcp`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** OAuth 2.1 + PKCE (`S256`), Dynamic Client Registration (RFC 7591), and Client ID Metadata Document (CIMD)
- **Official MCP Registry:** `io.oasisapp/oasis` ([registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.oasisapp))
- **Documentation:** [oasisapp.io/ai](https://oasisapp.io/ai)
- **Pricing:** Included in Oasis (\$297/mo flat, or \$397/mo over 10,000 orders/mo — 30-day free trial, no credit card required)

---

## Quick Setup

### Claude (Web, Desktop, iOS, Android)
1. Open **Settings → Connectors → Add custom connector** (or find **Oasis** in the Claude Connectors Directory once approved).
2. Enter:
   - **Name:** `Oasis`
   - **URL:** `https://dashboard.oasisapp.io/mcp`
3. Click **Connect** and sign in with your Oasis account.

### Claude Code (CLI)
```bash
claude mcp add --transport http oasis https://dashboard.oasisapp.io/mcp
```

### Cursor / Windsurf / Generic MCP Clients
Add to your MCP configuration (`mcp.json`):
```json
{
  "mcpServers": {
    "oasis": {
      "type": "streamable-http",
      "url": "https://dashboard.oasisapp.io/mcp"
    }
  }
}
```

---

## Available Tools (34 Read-Only Tools + Interactive Charts)

All 34 tools are annotated with `readOnlyHint: true`, `destructiveHint: false`, and `idempotentHint: true`. Customer names, emails, and addresses are never returned.

### Core Overview & Pacing
| Tool | Description |
|---|---|
| `list_brands` | List brands accessible to your Oasis login (currency, timezone, connected platforms, last sync) |
| `get_overview` | Live Home figures (sales, net profit, MER, blended ROAS, CPA, NC-CPA, platform totals) with period deltas |
| `get_daily` | Daily, weekly, or monthly table of Shopify, Meta, Google, TikTok, Klaviyo, and blended totals |
| `get_hourly` | Hour-by-hour intraday sales, orders, ad spend, and email pacing |
| `get_month_end` | Projected month-end sales based on current run rate |

### Multi-Touch Attribution, Incrementality & Light MMM
| Tool | Description |
|---|---|
| `get_attribution` | Deduplicated channel attribution across Oasis Attribution, Last Click, First Click, Linear, Time Decay, Position-Based, and Total Impact |
| `list_custom_attribution_models` | List saved custom attribution models from your Oasis model picker |
| `evaluate_custom_attribution` | Evaluate saved or on-the-fly custom attribution formulas (up to 365-day lookback) against Oasis Attribution & Last Click |
| `get_channel_paths` | Channel assist vs. close ratios and top converting multi-touch paths |
| `get_order_journeys` | PII-free anonymized order touchpoint journeys and post-purchase survey answers |
| `get_journeys` | Anonymized attribution journey summaries |
| `get_diminishing_returns` | Light MMM marginal ROAS & saturation curves per paid channel |
| `get_geo_holdout_experiments` | Design balanced geo-holdout tests or inspect real incremental ROAS vs. platform ROAS |
| `get_dashboard_annotations` | Promo days, launches, and experiment markers |

### Paid Ads, Creative & Email Analytics
| Tool | Description |
|---|---|
| `get_ads` | Meta creative analytics: spend, ROAS, CPA, thumbstop, hold rate, ThruPlay rate, conversion rate |
| `get_campaigns` | Cross-channel campaign performance across Meta, Google, and TikTok |
| `get_meta_breakdowns` | Meta delivery breakdowns (age, gender, country, placement, device) and delivery anomalies |
| `get_google_search_terms` | Google Ads search terms with brand vs. non-brand split |
| `get_google_shopping_products` | Google Shopping & PMax spend joined beside Shopify product revenue and POAS |
| `get_klaviyo` | Klaviyo flow and campaign revenue, opens, clicks, and revenue per recipient |

### Store Operations, LTV, Inventory & Tracking Health
| Tool | Description |
|---|---|
| `get_products` | Product & variant/size sales joined with current stock |
| `get_stock` | Stock on hand, daily velocity, and runway in days by size/SKU |
| `get_cohorts` | Monthly acquisition cohorts, cumulative LTV, and repeat purchase rates |
| `get_cohort_ltv_payback` | 30/60/90/180/365-day LTV, net profit per customer, and CAC payback days by channel, ad, product, or discount |
| `get_discounts` | Promo and discount code revenue, orders, and total discount given |
| `get_markets` | Sales and ad economics broken down by country |
| `get_landing_pages` | Session entry pages ranked by ATC rate, checkout rate, CVR, and revenue |
| `get_shopify_disputes` | Shopify Payments chargebacks, amount at risk, due dates, and win rate |
| `get_health_findings` | Ecommerce Health Score (0–100) and automated audit findings |
| `get_hydrate_signal_health` | Oasis Hydrate 0–100 Hydration Score, Meta EMQ, match-key coverage, CAPI queue health, and setup audit |
| `get_hydrate_setup_guide` | Complete Oasis Hydrate setup, deduplication, and CNAME/DNS audit playbook |

### Interactive Oasis Charts (MCP App)
| Tool | Description |
|---|---|
| `get_chart_catalogue` | Available figure IDs, 18 widget types, splits, and templates |
| `list_chart_boards` | List saved Oasis Charts boards |
| `render_chart_board` | Render an interactive Oasis Charts dashboard (KPI tiles, charts, P&L statements) inline inside Claude or ChatGPT |

---

## Example Prompts
- *"Show me our Shopify sales, real net profit, MER, and blended ROAS over the last 30 days compared to the prior period."*
- *"Compare Meta, Google, TikTok, and Klaviyo under Oasis Attribution vs. Last Click for the last 30 days."*
- *"Rank our top 10 Meta ad creatives by spend this month with ROAS, CPA, thumbstop rate, and hold rate."*
- *"Which sizes of our best-selling products have less than 21 days of stock runway left?"*
- *"Audit our Oasis Hydrate signal health and Meta EMQ, and tell me if anything is misconfigured."*
- *"Render the executive Oasis Charts board for the last 30 days."*

---

## Security & Privacy
- **Read-only by design:** No tool can modify Shopify orders, ad campaigns, budgets, or settings.
- **No customer PII:** Customer names, emails, phone numbers, and shipping addresses are never exposed.
- **Per-user OAuth 2.1:** Access tokens are scoped strictly to the brands authorized for the signed-in Oasis user and can be revoked anytime in Oasis Settings.
- **Privacy Policy:** [dashboard.oasisapp.io/privacy](https://dashboard.oasisapp.io/privacy)
- **Terms of Service:** [dashboard.oasisapp.io/terms](https://dashboard.oasisapp.io/terms)
- **Support:** `hello@oasisapp.io`
