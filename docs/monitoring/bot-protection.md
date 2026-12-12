---
sidebar_position: 10
title: Bot Protection
description: What Pulsar does when a host's or CDN's bot protection answers its checks instead of your store, and how to let Pulsar through Anubis, Cloudflare and other protection.
keywords: [bot protection, anubis, hypernode, cloudflare challenge, waf, allowlist, user agent, PulsarMonitoring, headless chrome, monitoring blocked]
---

# Bot Protection

Many hosts and CDNs put bot protection in front of a store: Anubis (used by Hypernode and others), Cloudflare challenges, AWS WAF, DataDome and similar. When it decides a request looks automated, it answers with its own page: a check the visitor's browser has to pass, or a refusal.

Often that page comes with HTTP 200. A monitor that only looks at the status code then reports the store as up while it never saw the store. Pulsar recognises these pages and tells you instead.

## What Pulsar does

- **It reports the check as blocked, not as up or down.** The check's message starts with "Blocked by bot protection" and names the product, for example Anubis. Pulsar did not reach your store, so the check says nothing about it either way: it is left out of your uptime figures and does not raise a site down, page or checkout alert.
- **It raises one alert.** "Checks blocked by bot protection" is a warning, one per site, whichever kind of check ran into the protection. For HTTP checks it is raised when two checks in a row are blocked; for browser checks and checkout flows on the first.
- **It closes the alert by itself** once every kind of check reaches the store again.
- **Browser checks wait for a challenge.** A challenge that a browser passes by itself (Anubis's proof of work, a JavaScript check) is given up to 20 seconds; the check then carries on with your store. Only a challenge that does not clear, or a refusal, is reported.

This applies on every plan.

## How Pulsar identifies itself

| Check | User agent |
|---|---|
| HTTP checks, health and Magento checks | Starts with `PulsarMonitoring/1.0` |
| Browser checks and checkout flows | Chrome's own user agent followed by `PulsarMonitoring/1.0`, for example `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36 PulsarMonitoring/1.0` |

Every request from Pulsar contains `PulsarMonitoring`. Allow that in your protection and both kinds of check get through. If you set a custom user agent for a site, HTTP checks send that instead.

Checkout flows also send an `X-Pulsar-Synthetic` header to your store's own domain, which you can use in a rule as well.

## Where Pulsar's checks come from

Every check, HTTP and browser alike, leaves from one of these addresses:

```
212.38.178.7
212.38.178.8
```

Allowing them by address is the stricter choice: a user agent can be copied by anyone, a source address cannot. This list was last updated on 12 December 2026; if the addresses change, this page changes with them.

## Letting Pulsar through

### Anubis

Anubis challenges requests whose user agent looks like a browser and lets most others through, so Pulsar's HTTP checks usually pass without any change. Browser checks and checkout flows get the challenge and pass it within a few seconds.

To skip the challenge for Pulsar, add a rule above the others in your bot policy:

```yaml
bots:
  - name: pulsar-monitoring
    user_agent_regex: PulsarMonitoring
    action: ALLOW
```

On a managed host such as Hypernode, ask the host to add it if you cannot edit the policy yourself.

### Cloudflare

Create a WAF custom rule with the expression below and the action **Skip**, ticking the protections to skip. On Cloudflare's free plan Bot Fight Mode cannot be skipped by a rule; there, allow the two addresses [below](#where-pulsars-checks-come-from) with an IP Access Rule instead.

```
(http.user_agent contains "PulsarMonitoring")
```

### Other protection

Allow the user agent `PulsarMonitoring` in the product's allow list, or the two addresses under [Where Pulsar's checks come from](#where-pulsars-checks-come-from).

## What Pulsar recognises

| Product | Recognised by |
|---|---|
| Anubis | Its challenge and "Access Denied" pages |
| Cloudflare | The `cf-mitigated` header, "Just a moment..." and block pages |
| AWS WAF | The `x-amzn-waf-action` header |
| Vercel | The `x-vercel-mitigated` header |
| DataDome, Imperva, Sucuri, HUMAN, Akamai | Their challenge or block pages |

A protection page Pulsar does not recognise is still caught if you add a [content check](./http-checks#content-check) with a text your store always shows, such as "Add to Cart": the protection's page does not have it.

## Limits

- Pulsar does not solve CAPTCHAs or other challenges that need a person, and does not disguise itself as a visitor. A check that needs one is reported as blocked until you allow Pulsar.
- A challenge adds a few seconds to a browser check's or flow's first page, on every run: each run starts as a first-time visitor with no cookies.
- If protection covers only some paths, only the checks on those paths are blocked; the alert stays open until they get through too.
