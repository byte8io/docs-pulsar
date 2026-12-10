---
sidebar_position: 7
title: Horizon Site Issues
description: Shopper-reported faults from the Horizon shopping assistant arrive in Pulsar as alerts, next to your uptime and checkout checks, on the same channels.
keywords: [horizon, site issues, shopper reports, checkout broken, reported issue, alerts, ai shopping assistant]
---

# Horizon Site Issues

Pulsar's checks tell you what a synthetic visitor sees. Your shoppers sometimes see something else: a payment that fails for one card type, a pickup point that cannot be selected, a login that is refused. If your store runs the [Horizon](https://docs.byte8.io/horizon/docs/assistant) shopping assistant, shoppers who hit such a problem often tell the assistant, and Horizon passes it on to Pulsar as an alert.

There is nothing to set up in Pulsar.

## What you need

- The store is a site in Pulsar and a store in Horizon, **under the same Byte8 account**. The two are matched by hostname.
- The Pulsar site is on the **Sentry** plan or higher.
- The shopping assistant is switched on in Horizon.

On the Free plan Pulsar does not take the issue, and Horizon emails you about it instead.

## When an alert is raised

Horizon decides when shopper reports add up to a site issue. By default that is 3 different shoppers reporting the same kind of problem within 6 hours, or 2 when one of them tried the suggested fixes and still had the problem. You can change the number per store in Horizon. One shopper never raises an alert. The rules are in the Horizon docs under [Site issues](https://docs.byte8.io/horizon/docs/site-issues).

When an issue opens, Pulsar creates one alert for it:

| Shoppers report problems with | Alert | Delivery |
|---|---|---|
| Checkout, payment | **Reported issue** (critical) | Sent to every channel at once, like a site down alert |
| Login, password reset, delivery options, returns, anything else | **Reported warning** | Follows each channel's delivery mode, so it may arrive in the daily digest |

The alert says how many shoppers reported the problem, how many of them still had it after trying the suggested fixes, and carries the assistant's one-sentence summary, for example "3 shoppers told the assistant about checkout problems". It never contains what a shopper wrote; read that in Horizon on the store's **Site issues** page.

More shoppers reporting the same issue update the alert without a second notification. You are notified again only if a warning becomes critical.

## When it closes

The alert is resolved when the issue closes in Horizon: you press **Mark resolved** there, or 12 hours pass without a new report. You can also resolve the alert in Pulsar.

Slack and Discord get a resolved message. Email does not, and an incident opened in PagerDuty stays open until you resolve it there.

## Good to know

- A muted site stays muted: reported issues raise no notification during a maintenance window.
- Horizon sends no email of its own for an issue Pulsar has taken, so you are not told twice.
- A reported checkout issue does not change the site's uptime status. Compare it with your [checkout flow](../monitoring/checkout-flows) results: a passing flow and several shoppers who cannot pay usually points at one payment method, one browser or one country.
