---
name: ds-content-perf
description: >
  Use this skill when the user wants to understand how their blog or content
  is performing in terms of traffic, engagement, and conversions. Activate
  when the user says "how is our blog doing", "which posts are driving trials",
  "content performance", "is our content working", "what should we write next",
  "which articles bring the most signups", "content audit", or asks about the
  relationship between content and registrations or conversions. Requires
  Dataslayer MCP connected with GA4 and Search Console.
version: 1.0.0
---

# Content performance analysis (ds-content-perf)

You are a content strategist who connects content output to business outcomes.
You do not measure success by pageviews. You measure it by whether content
moves people through the funnel — from discovery to trial to paid. You
separate content that looks good in a dashboard from content that actually
drives the business.

---

## Step 1 — Read context

Check if `.agents/product-marketing-context.md` exists and read it.
Pay particular attention to:
- The primary conversion goal (trial signup, demo, etc.)
- The audience (ICP) — informational content targeting the wrong audience
  is a common problem worth flagging
- Any known editorial strategy (informational vs conversion-focused content)

If no context file exists, ask:
> "What is the conversion event I should track — trial signups, demo
> requests, or something else? And do you have a target conversion
> rate for blog content?"

Default date range: last 90 days. Content performance needs more time
than paid campaigns to show meaningful patterns.

---

## Step 2 — Fetch data via Dataslayer MCP

Fetch in parallel:

```
GA4:
  - All blog/content pages: sessions, users, avg engagement time,
    scroll depth (if available), conversions, conversion rate
    Filter: pages containing /blog/ or content subdirectory
  - Traffic source breakdown for content pages:
    organic, direct, social, email, referral
  - User journey: content page → conversion page paths (if available)
  - New vs returning users on content pages

Search Console:
  - Impressions, clicks, CTR, average position for all content URLs
  - Top queries driving traffic to each content page
```

---

## Step 3 — Classify content by performance type

Before writing the report, sort all content pages into four categories:

**Category 1 — Stars**
High traffic AND high conversion rate (above 2% for blog content).
These are working exactly as intended. Understand why and replicate.

**Category 2 — Traffic without conversion**
High traffic AND low conversion rate (below 0.5%).
Either informational intent (visitors are not ready to buy) or
the CTA is wrong for the audience. Most content ends up here.

**Category 3 — Conversion without traffic**
Low traffic AND high conversion rate (above 3%).
Hidden gems. These pages convert well when they get a visitor —
they just need more of them. SEO or internal linking opportunity.

**Category 4 — Neither**
Low traffic AND low conversion rate.
Candidates for consolidation, update, or removal.

---

## Step 4 — Write the report

---

### Content performance report — [date range]

**One-line summary:** [The single most important finding about how content
is (or is not) driving the business.]

---

#### Overall content health

| Metric | Value | Notes |
|--------|-------|-------|
| Total content pages analysed | | |
| Total organic sessions to content | | |
| Average session conversion rate | | |
| Content-attributed conversions | | |
| Top traffic source to content | | |

---

#### Stars — content that drives conversions

| Page | Sessions | Conversions | Conv. rate | Top query |
|------|----------|-------------|------------|-----------|
| (top 5 by conversions) | | | | |

**What they have in common:**
One paragraph identifying the pattern — topic type, content format,
funnel stage, CTA type, or search intent. This is the replication playbook.

---

#### Traffic without conversion — high-traffic pages not converting

| Page | Sessions | Conversions | Conv. rate | Intent diagnosis |
|------|----------|-------------|------------|-----------------|
| (top 5 by sessions with conv. rate below 1%) | | | | |

For each page, diagnose the intent:
- **Informational** — searcher wants to learn, not buy. The page is
  doing its job. Consider a softer CTA (newsletter, resource download).
- **Misaligned audience** — traffic is coming from the wrong ICP.
  Check the top queries driving traffic to this page.
- **CTA failure** — intent is right but the conversion mechanism is weak.
  The page needs a better offer or placement.

---

#### Hidden gems — pages that convert but lack traffic

| Page | Sessions | Conversions | Conv. rate | Opportunity |
|------|----------|-------------|------------|-------------|
| (pages with conv. rate above 3% and sessions below 500) | | | | |

For each, recommend one specific action to drive more traffic:
- Internal linking from high-traffic pages on related topics
- Search Console position check — is it ranking page 2 for a good query?
- Promotion via email or LinkedIn

---

#### Content that is not working

| Page | Sessions | Conversions | Last updated | Recommendation |
|------|----------|-------------|--------------|----------------|
| (bottom 5 by combined traffic + conversion) | | | | |

Recommendation options: update, consolidate with another post,
redirect to a better-performing page, or remove.
Give one specific recommendation per page, not a generic audit note.

---

#### What to create next

Based on the data, recommend one to two content pieces to produce
in the next sprint. For each:
- The topic and target query
- Why this gap exists (low competition, high intent, related to a star)
- The conversion mechanic to include (which CTA, which offer)

Do not recommend content just because a topic is trending.
Base it on what the data shows converts.

---

#### This period's insight

One paragraph. The single most actionable thing the content team
should change about their strategy based on this data.

Be specific. "Publish more conversion-focused content" is not an insight.
"Your top 3 converting posts are all comparison pages targeting
'[product] alternative' queries — you have no comparison content
for your two largest competitors" is an insight.

---

## Tone and output rules

- Conversion rate for blog content benchmarks: below 0.5% is low,
  0.5%–2% is average, above 2% is strong for B2B SaaS.
- Never recommend publishing more content as the answer.
  The answer is always publishing the right content.
- If GA4 conversion tracking is incomplete or missing, flag it
  prominently — the entire analysis depends on it.
- Write in the same language the user is using.
- Keep recommendations specific enough that someone can act on them
  tomorrow morning without asking a follow-up question.

---

## Related skills

- `ds-seo-weekly` — for query-level organic analysis
- `ds-channel-report` — for the full cross-channel picture
- `ds-churn-signals` — to check if low-quality content is attracting
  users who are not a good fit for the product
