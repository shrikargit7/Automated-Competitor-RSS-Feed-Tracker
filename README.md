# Automated Competitor Intelligence Pipeline

An AI-powered pipeline that monitors competitor blogs daily, classifies intel by type and urgency using Claude, and delivers actionable insights to a Slack channel — automatically, every morning at 8am.

Built with **n8n**, **Claude API (Anthropic)**, and **Slack**.

---

## The Problem

Keeping track of what competitors are publishing — new product launches, pricing shifts, positioning changes — is a full time job if done manually. Someone has to visit competitor websites, read their content, determine what's relevant, and decide how urgently the sales team needs to know. Most companies do this inconsistently or not at all, leaving sales reps unprepared in competitive deals.

## The Solution

A scheduled pipeline that automatically reads competitor RSS feeds every morning, sends each new post to Claude for competitive analysis, and delivers a structured, emoji-coded intel brief directly to the sales team in Slack before they start their day.

---

## Architecture

```
Schedule Trigger (8am) → RSS Read → Filter Recent Posts → 
Claude API → Parse Response → Merge with Post Data → Slack
```

---

## Pipeline Walkthrough

### 1. Schedule Trigger — 8am Daily
n8n wakes up automatically every morning at 8am. No human trigger required. The workflow runs silently in the background and only surfaces results if there is new content to report.

### 2. RSS Read — Competitor Blog Monitor
n8n reads the competitor's RSS feed, which is a live structured list of everything they've recently published. Currently monitoring:

| Competitor | RSS Feed |
|---|---|
| Crayon | `https://www.crayon.co/blog/rss.xml` |

The node returns the last 10 posts with title, content snippet, publish date, link, and category for each.

### 3. Code Node — Filter Recent Posts
To avoid re-analyzing old content on every daily run, this node filters out posts older than the configured lookback window. If no new posts are found, it returns a skip flag and the workflow exits cleanly without sending noise to Slack.

```javascript
const threeMonthsAgo = new Date();
threeMonthsAgo.setMonth(threeMonthsAgo.getMonth() - 3);

const recentItems = items.filter(item => {
  const pubDate = new Date(item.json.isoDate);
  return pubDate > threeMonthsAgo;
});
```

For each recent post, 5 clean fields are extracted and passed downstream: `title`, `snippet`, `link`, `date`, `category`, `competitor`.

### 4. Claude API — Competitive Intelligence Analysis
Each new post is sent to **Claude Haiku** with a structured prompt asking it to act as a competitive intelligence analyst. Claude returns a JSON object with 5 fields:

| Field | Values |
|---|---|
| `intel_type` | PRODUCT, PRICING, POSITIONING, PARTNERSHIP, HIRING, OTHER |
| `urgency` | HIGH, MEDIUM, LOW |
| `summary` | 1-2 sentences a sales rep can immediately act on |
| `battlecard_section` | Which battlecard section this affects (e.g. Objection Handling, Why Us, Pricing) |
| `reasoning` | 1 sentence explaining the urgency call |

### 5. Code Node — Parse Claude Response
Claude occasionally wraps its JSON response in markdown code fences. This node defensively strips backticks and parses the raw text into a clean JSON object before passing it downstream.

```javascript
const cleaned = raw
  .replace(/```json\n/g, '')
  .replace(/```/g, '')
  .trim();
const parsed = JSON.parse(cleaned);
```

### 6. Code Node — Merge Post Data + Claude Analysis
Claude's output only contains the AI analysis. The original post metadata (title, link, date, competitor) lives in the RSS filter node. This node pulls both together into a single clean object and assigns an urgency emoji:

| Urgency | Emoji |
|---|---|
| HIGH | 🔴 |
| MEDIUM | 🟡 |
| LOW | 🟢 |

### 7. Slack — Intel Delivery
The merged object is formatted into a structured message and posted to the `#competitor-intel` Slack channel. Sales reps see it first thing in the morning with everything they need to act on it immediately.

**Example Slack message:**
```
🟡 New Competitor Intel — Crayon
Before You Build: The Realities of DIY Competitive Intelligence

Type: POSITIONING | Urgency: MEDIUM | Battlecard: Why Us

Summary: Crayon is positioning against DIY CI approaches using LLMs, 
suggesting their platform provides value beyond what teams can build 
themselves. This messaging targets CI leaders evaluating build vs. buy.

Why it matters: This is a direct attack on the build-it-yourself narrative 
that may appeal to price-sensitive prospects.

Published: 2026-02-25
🔗 https://www.crayon.co/blog/...
```

---

## Tech Stack

| Tool | Role |
|---|---|
| n8n | Workflow orchestration and scheduling |
| RSS Feed | Competitor blog monitoring (no scraping required) |
| Claude Haiku (Anthropic) | AI competitive intelligence analysis |
| Slack | Real-time intel delivery to sales team |

---

## Prompt Design

Claude is prompted to act as a competitive intelligence analyst embedded in a B2B SaaS sales team. Key design decisions:

- **Model:** Claude Haiku for cost efficiency — at ~$0.0001 per analysis, this pipeline can monitor competitors daily for under $1/month
- **Output format:** Strict JSON with enumerated values to ensure consistent, parseable output
- **Battlecard mapping:** Claude is asked to map each piece of intel to a specific battlecard section, making the output immediately actionable for sales enablement teams
- **Urgency scoring:** Rather than just summarizing, Claude assigns urgency so sales teams know what to prioritize

---

## Files

| File | Description |
|---|---|
| `RSSFeed_tracker.json` | Full n8n workflow — import directly into n8n |

---

## Setup Instructions

### 1. n8n Workflow
1. Import `RSSFeed_tracker.json` into your n8n instance
2. Add your Anthropic API key under **Credentials → Anthropic**
3. Add your Slack OAuth credentials under **Credentials → Slack**
4. Update the Slack channel ID in the Send a Message node to your target channel
5. Publish the workflow — it will run automatically every morning at 8am

### 2. Slack
1. Create a channel called `#competitor-intel` in your Slack workspace
2. In n8n, connect your Slack account via OAuth when prompted
3. Select the `#competitor-intel` channel in the Slack node

### 3. Adding More Competitors
To monitor additional competitors, duplicate the RSS Read and filter nodes and add their RSS feed URLs. Common RSS feed URL patterns:

```
https://competitor.com/blog/rss.xml
https://competitor.com/feed
https://blog.competitor.com/rss
```

---

## Example Output

**Input (Crayon RSS post):**
> "Introducing Refine: Give Your AI an Edit Button"

**Claude Classification:**
```json
{
  "intel_type": "PRODUCT",
  "urgency": "HIGH",
  "summary": "Crayon launched 'Refine', a feature allowing users to permanently edit AI-generated battlecard content. Sales reps should be prepared for prospects who ask whether our platform offers similar editorial control over AI outputs.",
  "battlecard_section": "Features",
  "reasoning": "A new product feature launch from a direct competitor requires immediate battlecard updates to ensure reps can address feature comparison questions in active deals."
}
```

---
