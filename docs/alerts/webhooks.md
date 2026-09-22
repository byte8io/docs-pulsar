---
sidebar_position: 6
title: Webhooks
description: Custom outbound webhooks for Pulsar alerts are on the roadmap. Today, integrate via email, Slack, Discord, or PagerDuty.
keywords: [webhooks, custom integration, alert webhooks, monitoring webhooks, roadmap]
---

# Webhooks

:::info Not yet available
Custom outbound webhooks — a user-defined HTTPS endpoint that receives a JSON payload for every alert — are on the Pulsar roadmap but **not yet available**. This page will document the payload schema, signing, and retry behaviour once the feature ships.
:::

## Available notification channels today

Until custom webhooks land, Pulsar delivers alerts through these channels:

- **[Email](./email-notifications)** — the default channel
- **[Slack](./slack-integration)** — incoming webhook or bot token
- **[Discord](./discord-integration)** — incoming webhook
- **[PagerDuty](./pagerduty-integration)** — Events API v2, for on-call escalation

Slack and Discord are configured with **incoming webhook URLs from those platforms** — that's different from Pulsar sending to an arbitrary endpoint of your own. If you need Pulsar to push alerts into a custom system, PagerDuty's Events API is the closest fit today, or [let us know](mailto:support@byte8.io) what you're integrating with.
