---
sidebar_position: 1
title: Alerts Overview
description: Learn how Pulsar's intelligent alerting system notifies you of Magento store issues. Configure email, Slack, Discord, and PagerDuty notifications.
keywords: [alerts, notifications, magento alerts, downtime alerts, alert management, monitoring alerts]
---

# Alerts Overview

Pulsar's alerting system notifies you when issues are detected with your monitored sites.

## How Alerts Work

1. A check detects an issue (HTTP failure, JS error, checkout failure), or your Horizon shopping assistant [reports one](./horizon-site-issues)
2. Pulsar creates an alert record
3. Notifications are sent through configured channels
4. Alert remains open until the issue is resolved or manually acknowledged

## Alert Types

| Type | Trigger |
|------|---------|
| **Down** | Site is unreachable or returns error status |
| **Degraded** | Response time exceeds threshold |
| **JS Error** | JavaScript error detected |
| **Checkout Failed** | Checkout flow step failed |
| **Dependency Failing** | A monitored [third-party dependency](../monitoring/third-party-dependencies) serves an error, a stub, or a too-small response |
| **Consent Violation** | [Consent Guard](../monitoring/consent-guard) observed tracking requests firing without a consent decision |
| **DNS Change** | A monitored [DNS record](../monitoring/dns-monitoring) changed (NS/MX changes flagged as a possible hijack) |
| **DNS Blocklist** | A resolved IP was found on a DNS blocklist |
| **Health Issue** | A [Magento health collector](../monitoring/health-monitoring) reported degraded/critical status |
| **Security Advisory** | A published CVE affects your store's Magento version (and no matching patch was detected) |
| **Checks Blocked** | Bot protection in front of the site answers Pulsar's checks with its own page, so Pulsar cannot see the site (see [Bot protection](../monitoring/bot-protection)) |
| **Reported Issue** | Several shoppers told your [Horizon](./horizon-site-issues) shopping assistant that the checkout or payment does not work (Sentry plan and higher) |
| **Reported Warning** | The same for login, password reset, delivery options, returns and other faults |

Incident-severity alerts (Down, Checkout Failed, Dependency Failing, Consent Violation, Reported Issue, security compromises, and security advisories) always page instantly. Lower-severity alerts can roll into a daily digest depending on your channel's delivery mode.

## Alert Lifecycle

```
Created → Notified → Resolved/Acknowledged
```

### Created
When an issue is first detected, an alert is created.

### Notified
Notifications are sent through all configured channels (email, Slack, Discord, etc.).

### Resolved
The alert auto-resolves when:
- The site returns to healthy status
- It stays healthy for the configured number of consecutive checks (anti-flap confirmation; default 2)

### Acknowledged
Manually acknowledge an alert to stop notifications while investigating.

## Alert Deduplication

Pulsar prevents alert fatigue through intelligent deduplication:

- Multiple failures of the same type are grouped
- Notifications are only sent for new issues
- Resolved alerts include downtime duration

## Notification Channels

Configure how you receive alerts:

| Channel | Use Case |
|---------|----------|
| [Email](./email-notifications) | Default, always-on alerting |
| [Slack](./slack-integration) | Team visibility, quick response |
| [Discord](./discord-integration) | Team chat integration |
| [PagerDuty](./pagerduty-integration) | On-call escalation |

## Muting Alerts

During maintenance windows, you can mute alerts:

1. Open the site in Pulsar
2. Click **Mute** in the toolbar
3. Checks continue but alerts are suppressed
4. Click **Unmute** when maintenance is complete

:::tip
Muting is per-site. Use it during deployments or known maintenance.
:::

## Alert History

View past alerts for a site:

1. Navigate to the site
2. Click **Alerts** tab
3. Filter by date range or status

How long historical data is retained depends on your plan (from 7 to 365 days).
