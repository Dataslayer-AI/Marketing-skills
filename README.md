# Dataslayer Marketing Skills for Claude Code

**The only marketing skills that work with real data.** Connect Claude to your actual Google Ads, GA4, Search Console, Meta Ads, LinkedIn Ads and 50+ platforms — no copy-pasting, no exports, no manual work.

Works with [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Cursor, Windsurf, and any agent that supports the [Agent Skills spec](https://agentskills.io).

---

## Table of contents

- [Installation](#installation)
- [Requirements](#requirements)
- [What is Dataslayer](#what-is-dataslayer)
- [Why this is different](#why-this-is-different-from-every-other-marketing-skills-repo)
- [Skills overview](#skills-overview)
- [ds-brain](#ds-brain)
- [ds-report-pdf](#ds-report-pdf)
- [ds-paid-audit](#ds-paid-audit)
- [ds-channel-report](#ds-channel-report)
- [ds-seo-weekly](#ds-seo-weekly)
- [ds-content-perf](#ds-content-perf)
- [ds-churn-signals](#ds-churn-signals)
- [Quick start](#quick-start)
- [Supported platforms](#supported-platforms)
- [Contributing](#contributing)

---

## Installation

These skills work in two environments. Choose the one that matches how you use Claude.

### On claude.ai (web, desktop, or mobile app)

Upload the zip file directly — no terminal needed.

1. Download **[dataslayer-skills.zip](https://github.com/Dataslayer-AI/Marketing-skills/releases)**
2. Go to [claude.ai](https://claude.ai) → Settings → Skills
3. Click **Upload skill** and select the zip file
4. Done — the skills are available in every conversation

No installation. No command line. Just upload and start using them.

---

### With Claude Code (terminal — for developers)

If you use [Claude Code](https://docs.anthropic.com/en/docs/claude-code):
```bash
# Option A — CLI
npx skills add Dataslayer-AI/Marketing-skills

# Option B — Clone and copy
git clone https://github.com/Dataslayer-AI/Marketing-skills.git
cp -r Marketing-skills/skills/* .agents/skills/
cp -r Marketing-skills/agents/* .agents/
```

Or via the Claude Code plugin system:
```
/plugin marketplace add Dataslayer-AI/Marketing-skills
/plugin install dataslayer-skills
```

---

## Requirements

1. **A Dataslayer account** — [sign up free](https://app.dataslayer.ai/signup)
2. **Dataslayer MCP installed** — [setup guide](https://dataslayer.ai/mcp) (~5 minutes)
3. **Claude Code** or any agent that supports the Agent Skills spec

The Advanced plan or higher is required for MCP access.

---

## What is Dataslayer

[Dataslayer](https://dataslayer.ai) is a marketing data integration platform trusted by 2,000+ companies worldwide. It connects 50+ marketing platforms — Google Ads, Meta Ads, LinkedIn Ads, GA4, Search Console, TikTok Ads, and more — to destinations like Google Sheets, Looker Studio, BigQuery, Snowflake, and Excel.

Built by [Softpoint](https://dataslayer.ai/about-us), Dataslayer is ISO 27001 and ISO 27701 certified, independently audited for security and privacy.

The [Dataslayer MCP](https://dataslayer.ai/mcp) is what makes these skills different: it gives Claude direct, live access to your marketing data — no exports, no copy-pasting, no stale CSVs.

---

## Why this is different from every other marketing skills repo

Every other marketing skills repository gives Claude instructions on *how* to analyze your data. But when you actually run them, Claude says:

> "Sure! Please paste your campaign data below..."

These skills connect directly to the [Dataslayer MCP](https://dataslayer.ai/mcp). Claude fetches your real data automatically. No CSV exports. No copy-pasting. No context window limits.
```
# Every other skills repo:
You:   "Audit my Google Ads campaigns"
Claude: "Please paste your campaign performance data..."

# Dataslayer skills:
You:   "Audit my Google Ads campaigns"
Claude: [fetches live data] "Your Europe campaign has a CPA of €84
        vs your €52 target. The issue is audience overlap in ad group 3.
        Here are 3 specific actions to fix it this week."
```

---

## Skills overview

| Skill | What it does | Output |
|-------|-------------|--------|
| [`ds-brain`](#ds-brain) | Full marketing intelligence — 4 parallel agents, all channels at once | Analysis |
| [`ds-report-pdf`](#ds-report-pdf) | Branded client PDF report, generated and executed automatically | PDF file |
| [`ds-paid-audit`](#ds-paid-audit) | Paid media deep-dive: CPA, audiences, budget waste, creative fatigue | Analysis |
| [`ds-channel-report`](#ds-channel-report) | Weekly cross-channel digest with anomaly detection | Analysis |
| [`ds-seo-weekly`](#ds-seo-weekly) | SEO opportunities: quick wins, CTR problems, ranking drops | Analysis |
| [`ds-content-perf`](#ds-content-perf) | Content that converts vs content that just gets traffic | Analysis |
| [`ds-churn-signals`](#ds-churn-signals) | Accounts about to cancel — before they hit the button | Analysis |

---

## ds-brain

> **No other marketing skills repository does this today.**

`ds-brain` launches four specialized subagents simultaneously. While every other skill analyzes one channel at a time, `ds-brain` runs paid, organic, content, and retention in parallel — and then finds the connections between them.
```
You: "Give me the full picture"

Claude launches 4 agents at once:
├── ds-agent-paid     → Google Ads, Meta, LinkedIn data
├── ds-agent-organic  → Search Console, GA4 organic
├── ds-agent-content  → Blog performance, conversions by page
└── ds-agent-retention → At-risk accounts, MRR at risk

Claude synthesizes all four and finds cross-channel patterns:

"Your paid CPA improved 18% this month — but retention data shows
accounts acquired in the same period have a 34% lower activation rate.
The algorithm found cheaper traffic. It's the wrong audience.
Every euro saved in acquisition is being lost twice in churn.

This week's priority: pause the Europe PMax campaign and audit
audience signals before reactivating."
```

One command. Four agents running simultaneously. One clear priority for the week.

---

## ds-report-pdf

> **Turn any analysis into a client-ready PDF with a single command.**

`ds-report-pdf` fetches real data, analyzes it, writes Python code, executes it, and delivers a professional branded PDF — all automatically.

### Fully customizable in plain English

You never touch a config file unless you want to. Just tell Claude what you need:
```
"Generate the monthly report for Acme Corp.
Use their logo from https://acmecorp.com/logo.png,
brand color #1B2F6E, report in Spanish,
footer should say Prepared by Agency XYZ."
```
```
"Make it darker blue"
"Remove the retention section, not relevant for this client"
"Shorter — just 2 pages with the key numbers"
"Save these settings for Acme Corp"
```

Every preference is applied immediately and remembered for the rest of the session.

### What the PDF includes

- **Cover page** — client logo, brand colors, report period, agency footer
- **Executive summary** — top-line metrics in a scannable card grid
- **Channel performance** — tables with current vs previous period, color-coded changes
- **Key findings** — max 3, each with what happened, why it matters, what to do
- **Recommended actions** — numbered, prioritized, with expected impact
- **Page headers and footers** — client name, agency name, page numbers

### What you can customize

| Element | How to change it |
|---------|-----------------|
| Logo | "Use logo from [URL or file path]" |
| Brand color | "Use color #FF6B35" or "make it navy blue" |
| Language | "In Spanish" / "En français" / "Auf Deutsch" |
| Client name | "This report is for Acme Corp" |
| Agency name | "Prepared by Agency XYZ" |
| Date range | "Last month" / "Q1 2026" / "Last 30 days" |
| Channels | "Only Google Ads and organic" / "Add TikTok" |
| Sections | "Without the appendix" / "Add an executive summary" |
| Length | "Make it shorter" / "2 pages only" |
| Targets | "Our CPA target is €45" — shown as benchmark in tables |

### The agency workflow
```
Step 1: "Give me the full picture"
        → ds-brain analyzes everything in parallel

Step 2: "Generate the client report for Acme Corp"
        → ds-report-pdf produces the branded PDF

Step 3: Send the PDF directly to your client.
```

Two commands. Zero manual work. One PDF ready to send.

### Saving client settings

Once you have the right setup for a client, say:
```
"Save these settings for Acme Corp"
```

Claude writes `dataslayer-config.json` automatically. Next month:
```
"Monthly report for Acme Corp"
```

That's it. Logo, colors, language, channels — all remembered.

---

## ds-paid-audit

Deep-dive into paid media campaigns. Detects budget traps, audience mismatches, creative fatigue, and conversion tracking issues.
```
You: "Audit my paid campaigns"

Claude: [fetches Google Ads + Meta + LinkedIn via MCP]

"AUDIENCE MISMATCH IN PMAX EUROPE · Severity: High

What is happening: 'Pet Food & Supplies' audience is generating 39% of
conversions at a CPA of €124, vs your target of €52.

Why it matters: You are spending €1,800/month on users unlikely to be
your ICP, inflating your blended CPA by ~35%.

What to do: Add 'Pet Food & Supplies' as a negative audience signal.
Monitor for 7 days."
```

---

## ds-channel-report

Weekly cross-channel digest. Scans for anomalies (any metric moving ±25% week over week), forms hypotheses about the cause, and delivers a concise report with one clear "signal of the week."

---

## ds-seo-weekly

Classifies your Search Console data into four buckets before writing anything:

- **Quick wins** — queries ranking 4–15 with >200 impressions. One content update away from page 1.
- **CTR problems** — ranking 1–10 but CTR below 3%. Fix the title, not the content.
- **Ranking drops** — positions lost >5 places. Immediate investigation needed.
- **Conversion gaps** — high traffic pages with conversion rate below 0.5%.

---

## ds-content-perf

Separates content into four categories: stars (high traffic + high conversion), traffic without conversion, conversion without traffic (hidden gems), and neither. Tells you exactly what to publish next based on what the data shows actually converts.

---

## ds-churn-signals

Red / Amber / Green risk scoring for every active paid account. Surfaces MRR at risk before accounts cancel. Distinguishes between stated cancellation reason and real reason based on usage data.
```
"Stated reason: Too expensive
Usage data: 3 queries in 90 days, never ran a report
Real reason: Never got value. Price was the excuse, not the cause."
```

---

## Quick start
```
"Give me the full picture"
→ ds-brain (4 parallel agents, all channels)

"Generate the monthly report for my client"
→ ds-report-pdf (branded PDF, ready to send)

"Audit my paid campaigns"
→ ds-paid-audit

"Weekly marketing summary"
→ ds-channel-report

"What are my best SEO opportunities this week?"
→ ds-seo-weekly

"Which blog posts are driving the most trials?"
→ ds-content-perf

"Which accounts are about to cancel?"
→ ds-churn-signals
```

---

## Supported platforms

**Paid media:** Google Ads, Meta Ads (Facebook/Instagram), LinkedIn Ads, TikTok Ads, Reddit Ads, Microsoft Ads, Pinterest Ads

**Analytics:** Google Analytics 4, Google Search Console

**Destinations:** Google Sheets, Looker Studio, BigQuery, Snowflake, Excel

Full connector list at [dataslayer.ai/connectors](https://dataslayer.ai/connectors)

---

## Contributing

Found a bug or want to add a skill? PRs and issues welcome.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

---

## License

MIT — use freely.

---

*Built by [Dataslayer](https://dataslayer.ai) — the marketing data platform for teams that run on data.*