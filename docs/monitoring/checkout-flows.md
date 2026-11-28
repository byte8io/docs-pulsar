---
sidebar_position: 3
title: Checkout Flow Monitoring
description: Simulate complete purchase journeys through your Magento checkout. Catch payment integration issues and broken checkout flows before customers do.
keywords: [checkout monitoring, synthetic testing, magento checkout, purchase flow testing, ecommerce monitoring]
---

# Checkout Flow Monitoring

Checkout flow monitoring simulates a complete purchase journey through your Magento store, catching issues that simple page checks might miss.

## How It Works

Pulsar's synthetic checkout test runs in a real Chromium browser as a first-time visitor (no cookies, cold cache):

1. Loads a configurable product page and passes any consent banner or entry gate
2. Adds the product to cart and waits for the cart to confirm it
3. Navigates to checkout and passes any gate there
4. Verifies the checkout is usable — the shipping form is visible and the theme's loader is gone
5. **Optionally** continues through the shipping step: types a fixture address, waits for carrier rates, checks the method you expect is offered and, if you choose, opens the payment step

Nothing is ever ordered. The flow never clicks *Place Order*.

## Setting Up Checkout Flow Monitoring

To configure checkout flow monitoring for your site:

1. Go to **Sites** in the left-hand menu
2. Click on the site you want to configure
3. Find the **Checkout Flow Monitor** section
4. Configure the following settings:
   - **Product Path** - URL path to a test product (e.g., `/test-product.html`)
   - **Checkout Path** - URL path to checkout (e.g., `/checkout`)
   - **Theme** - Select your Magento theme (Luma, Hyvä, or Custom)
   - **Check Interval** - How often to run the checkout test
5. Toggle **Enable Checkout Flow Monitoring** to ON
6. Click **Save**

:::tip
Create a dedicated test product that's always in stock and has simple options.
:::

### Advanced: Custom Selectors

If you have a customized checkout, expand the **Advanced** section to configure custom CSS selectors:

| Selector | Description |
|----------|-------------|
| **Product Info Selector** | Element containing product details |
| **Add to Cart Button Selector** | The add to cart button (e.g., `#product-addtocart-button`) |
| **Cart Success Message Selector** | Element shown when item is added to cart |
| **Checkout Shipping Form Selector** | The shipping form element |

The shipping step has its own selectors (address form root, email field, shipping-method radios, *Next* button, payment-method item). Luma and Hyvä presets are built in; set them through the API for a custom checkout. Address fields themselves are found by Magento's standard `name` attributes (`firstname`, `street[0]`, `postcode`, …), which most one-step checkouts keep.

Click **Save** after configuring custom selectors.

## Flow Steps

| Step | Passes when |
|------|-------------|
| Load product page | The product info block is visible |
| Pass consent banner and gates (product page) | Recognised consent managers and your configured gates were dismissed |
| Click add to cart | The button became enabled and was not covered by an overlay |
| Wait for cart success | The success message appeared, or the mini cart shows an item |
| Navigate to checkout | The checkout URL loaded |
| Pass consent banner and gates (checkout) | As above, on the checkout page |
| Verify checkout loaded | The shipping form is visible and the checkout loader has gone |

With the **shipping step** enabled, four more steps follow:

| Step | Passes when | Typical failure it catches |
|------|-------------|----------------------------|
| Fill shipping address | Every field of the fixture address was accepted, no validation error shown | A validator rejecting real addresses, a form field renamed by a customisation |
| Pass gates on the shipping step | Gates that only appear once the destination is known were dismissed | An age-gate SDK that never initialises — the step reports the gate as *reachable and passable for the fixture*, which is not the same as a real verification succeeding |
| Verify shipping methods offered | After rates settled, at least one method is rendered — and the **required method** if you set one | Carrier rate requests failing, a carrier silently disappearing for a region |
| Proceed to payment step *(opt-in)* | A method is selected, *Next* pressed, at least one payment method rendered | Payment step not rendering, address rejected on *Next* |

The gate steps only show in a result when something was actually dismissed.

## Shipping Step

The base flow stops at "checkout loaded". That proves the page renders; it cannot see carrier rates that fail to load or an address validator that rejects every shopper. The shipping step covers that part of checkout.

### Enabling it

In the **Checkout Flow Monitor** card, expand **Shipping Step**:

| Setting | Meaning |
|---------|---------|
| **Run the shipping step** | On/off. Settings are kept when off. |
| **Fixture country** | Germany, United Kingdom, United States, Netherlands, France, Austria or Switzerland. Pulsar types a real postcode and city for that country with a street that does not exist. Must be a country you ship to. |
| **Cadence** | Every run, every 2nd, 3rd (default), 6th or 12th run of the flow. Each run leaves an abandoned cart on your store, so the shipping step runs less often than the base flow. |
| **Required shipping method** | Optional. Part of a carrier or method name, e.g. `DHL` or `Express`. The step fails when rates load without it. |
| **Address overrides** | Street, postcode, city, region, telephone — only if your shipping rules need a specific address. |
| **Continue to the payment step** | Off by default. Picks the required method (or the first one), presses *Next* and checks that at least one payment method renders. |

The shipping step is available on Guard and above.

### The synthetic shopper

Every shipping-step run identifies itself the same way, so you can keep it out of your tools:

- **Name:** `Pulsar Synthetic`
- **Email:** `pulsar+<site id>@synthetic.byte8.io` — shown in the card once the flow is configured. Mail to this domain is accepted and discarded.
- **Request header:** `X-Pulsar-Synthetic: <site id>` on every request to your store's domain (and its subdomains) in every flow run, base flow included. It is never sent to third-party hosts, so it cannot trip their CORS rules.

**Before you enable the shipping step**, exclude that email from anything that reacts to a cart or an email address:

| Tool | Where |
|------|-------|
| Klaviyo | *Lists & Segments → Suppressed profiles → Add*, or exclude the `@synthetic.byte8.io` domain in each abandoned-cart flow's trigger filter |
| Mailchimp | *Audience → Settings → Audience fields and MERGE tags* is not enough — add the address to the audience's **unsubscribed/suppressed** list, or filter the abandoned-cart journey on *Email address does not contain* `synthetic.byte8.io` |
| Dotdigital | Add to the account **suppression list** (*Contacts → Suppressed contacts*) |
| Google Analytics 4 | With the default consent setting (*decline optional cookies*) the flow never loads analytics tags behind a consent manager. Without a consent manager, add Pulsar's checker IP addresses (ask support for the current list) to an *Internal traffic* data filter |
| Magento abandoned-cart extensions | Most read `quote.customer_email`; add the address or domain to their exclusion/blacklist setting |

### What the Magento module does

With the Pulsar Magento module (`byte8/module-pulsar` 1.16+) installed:

- every quote a flow run touches is tagged with the synthetic email from the first add-to-cart, so even base-flow carts are identifiable;
- an hourly cron deletes those quotes after an hour;
- the checkout funnel collector ignores them;
- your developers can inject `Byte8\Pulsar\Api\IsSyntheticRequestInterface` to skip third-party calls — age or ID verification, fraud scoring, ERP cart sync — for synthetic runs. Ask the vendor of such a service whether they offer a sandbox; Pulsar cannot prove a real verification succeeds, only that the gate is reachable.

### Testing locally

The `pulsar` CLI runs the same flow from your machine:

```bash
pulsar check-flow --url https://shop.example --product-path /test-product.html \
  --shipping-step --country DE --required-method DHL
```

Add `--proceed-to-payment` to open the payment step, `--headful` to watch the browser.

## Status Determination

| Result | Status |
|--------|--------|
| All steps complete | **Up** |
| Any step fails | **Down** |
| JavaScript error during flow | **Down** |
| Timeout waiting for element | **Down** |

## Error Details

When a checkout flow fails, Pulsar reports:

- Which step failed
- What element was expected
- Any JavaScript errors captured

## Best Practices

### Test Product Setup

1. Create a simple product for testing
2. Ensure it's always in stock
3. Use a low price point
4. Disable any upsells or cross-sells on the test product

### Checkout Configuration

1. Enable guest checkout — the flow always shops as a guest
2. Make sure the fixture country is one you ship to, and that at least one carrier returns a rate for its postcode
3. If you set a **required shipping method**, use a stable part of its name (the carrier, not a price)

### Monitoring Schedule

- Run checkout flows less frequently than HTTP checks (every 5-15 minutes)
- Checkout flows count against your browser session quota

## Troubleshooting

### Flow Timeout

If flows consistently timeout:

- Check if selectors match your theme's implementation
- Verify the product is in stock
- Review page load performance

### Intermittent Failures

For occasional failures:

- Check for A/B tests that might change selectors
- Review third-party script interference
- Verify checkout customizations are loading consistently

### Custom Theme Issues

If using a custom theme:

1. Use browser DevTools to find the correct selectors
2. Test selectors manually before configuring
3. Update selectors after theme changes
