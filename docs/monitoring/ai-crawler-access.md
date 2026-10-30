---
sidebar_position: 8
title: AI Crawler Access
description: Know when GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Googlebot or Bingbot can no longer read your store — a robots.txt rule, a WAF rule, a region block or a bot challenge — before your products quietly drop out of AI answers.
keywords: [ai crawler, gptbot, oai-searchbot, claudebot, perplexitybot, robots.txt, ai search, answer engine optimization, aeo, geo blocking, cloudflare block ai bots]
---

# AI Crawler Access

ChatGPT search, Perplexity, Google AI Overviews, Copilot and Claude find products the same way Google does: by crawling the store. When a crawler is blocked, nothing breaks on your side. The shop simply stops being quoted, and nobody tells you.

Blocks arrive quietly: a developer adds `Disallow: /` for `GPTBot` and forgets `OAI-SearchBot` is a different token; a hosting WAF ships a new "bad bot" list; a geo rule that keeps non-EU shoppers out also keeps every AI crawler out, because they run from US datacenters; Cloudflare's **Block AI bots** toggle gets switched on.

AI Crawler Access fetches your store once a day as each AI crawler, reads your `robots.txt`, and alerts when a crawler that could read the store yesterday is blocked today.

## What it checks

For every crawler on the list, the check:

1. Evaluates `robots.txt` for the crawler's product token against the home page (and any extra paths you add). Polite crawlers obey it whatever the server would return.
2. Fetches the page with the crawler's exact `User-Agent` and compares the response with a normal browser fetch of the same page.
3. Classifies the outcome:

| Verdict | Meaning | Typical fix |
|---|---|---|
| **Allowed** | Page served. | Nothing to do. |
| **robots.txt** | A `Disallow` rule covers the page for this token. The report names the group and line. | Edit the rule under *Content › Design › Configuration › Search Engine Robots* or your SEO module. |
| **WAF / UA rule** | The crawler gets 403/405/406 while a browser gets 200. | Check the hosting firewall, Cloudflare WAF rules and bad-bot lists. |
| **Region rule** | HTTP 451, or the probe itself is refused by a geo rule. AI crawlers run from datacenters outside your market and are refused the same way. | Exempt the published crawler IP ranges, or accept that AI assistants will not see the store. |
| **HTTP auth** | HTTP 401. The site is behind basic authentication (staging). | Nothing, if this is not the live store. |
| **Challenged** | A bot-management interstitial instead of the page. | On Cloudflare, review *Block AI bots* and Bot Fight Mode and allow verified AI crawlers. |
| **Rate limited** | HTTP 429 on a handful of requests. | Raise the limit for verified crawlers. |
| **Unknown** | The probe could not tell (page missing, transport error). | No alert; look at the reason. |

### Which crawlers

By default the check covers every **search** and **answer-engine** crawler, the ones that put your products in front of shoppers:

- OpenAI: OAI-SearchBot, ChatGPT-User
- Anthropic: Claude-SearchBot, Claude-User
- Perplexity: PerplexityBot, Perplexity-User
- Google: Googlebot · Microsoft: Bingbot · Amazon: Amazonbot · DuckDuckGo: DuckAssistBot

**Model-training crawlers** (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, Meta-ExternalAgent, CCBot, Bytespider) are off by default. Many stores block them on purpose; turn them on if you want to know when that changes.

## Alerts

The check is **edge-triggered**. The first run records a baseline and never alerts. After that, one `ai_crawler_blocked` alert is raised when a crawler goes from *allowed* to any blocked verdict, listing each crawler and the rule or response that blocks it. A crawler you block deliberately stays quiet, and the alert does not repeat while the block persists.

`ai_crawler_blocked` is an advisory alert: it goes to the daily digest on channels in *incidents instant, rest daily* mode and never pages.

The check runs as its own `ai_crawler_access` check type, so it is off your uptime SLA.

## Setup

On the site page, open **AI Crawler Access › Enable**. Optional settings:

- **Also check model-training crawlers** — include GPTBot, ClaudeBot and the rest.
- **Extra paths** — a product and a category page, to catch rules that cover only part of the site. The home page is always fetched.
- **Check interval** — once a day by default; minimum one hour.

Available on **Guard** and above.

## What the probe cannot see

Pulsar probes from the UK. A rule that blocks only other regions, for example US datacenter ranges, passes here. Verified-bot gates treat our probe as an impersonator, so a *Challenged* verdict means "unverified crawler traffic is probably blocked; confirm the setting", not a definite block for the real, verified crawler.

For the full picture, pair this with the **AI readiness** report in Byte8 Horizon, which uses the same checker and adds a structured-data audit and the crawlers' actual visit history from your access log.
