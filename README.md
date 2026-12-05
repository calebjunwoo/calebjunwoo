### Caleb Junwoo Park

Growth and performance marketer who writes the tools he uses. I build data pipelines, ad dashboards and AI agents in Python and TypeScript, mostly to stop doing the same report by hand twice. Based in Melbourne.

#### What I work on

- Pulling Google Ads, Meta, GA4 and HubSpot data into one place and checking that the numbers actually join up
- Read-only AI agents that flag problems in ad accounts and hand the change to a person to approve
- Webhooks and scheduled jobs that cut reporting delays from a day to minutes

Stack: Python (FastAPI, SQLAlchemy, pytest), TypeScript (Next.js, React), SQL (PostgreSQL, BigQuery), GitHub Actions, MCP, Claude Code and Codex

#### Start here

| Repo | What it is |
|---|---|
| [multi-account-ads-monitor](https://github.com/calebjunwoo/multi-account-ads-monitor) | Python backend that watches many Google Ads accounts read-only, explains anomalies with an LLM and routes changes through human approval. 288 tests. |
| [b2b-revenue-attribution-pipeline](https://github.com/calebjunwoo/b2b-revenue-attribution-pipeline) | Python and SQL pipeline from ad spend to CRM revenue, checked against an independent oracle |
| [bilingual-knowledge-search](https://github.com/calebjunwoo/bilingual-knowledge-search) | Korean and English hybrid search on PostgreSQL and pgvector with cited answers, scored on held-out questions |
| [cross-channel-ads-dashboard](https://github.com/calebjunwoo/cross-channel-ads-dashboard) | Next.js app that connects Google Ads and Meta through OAuth and compares them side by side |
| [growth-metrics-kit](https://github.com/calebjunwoo/growth-metrics-kit) | Python calculators for CAC payback, LTV, K-factor and A/B sample size, on PyPI. The sample-size formula is checked by simulation. |
| [ads-mcp-server](https://github.com/calebjunwoo/ads-mcp-server) | TypeScript MCP server that lets an AI assistant read Google Ads and Meta Ads data, read-only, with a built-in anomaly check. Runs on synthetic data out of the box, on npm. 74 tests. |

Most client work lives in private repositories, so the contribution graph includes private activity. Public repos run on sample or synthetic data.

[calebjunwoo.com](https://calebjunwoo.com) · [LinkedIn](https://www.linkedin.com/in/caleb-junwoo-park)
