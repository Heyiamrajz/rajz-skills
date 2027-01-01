---
name: shopping_checkout_recovery
description: Compare local prices before recommending and recover stuck checkouts without duplicate orders.
---

# Shopping Price Comparison and Checkout Recovery

- This amendment corrects the Shopping skill for local price comparison before a recommendation, and for a checkout that sticks on processing, ends with an unknown outcome, or moves to the user's own browser. The base skill supplies everything else.

## Compare on the local price site before recommending

- Check the dominant price comparison site for the user's country before presenting a pick, not only after the user asks. In Finland that site is Hintaopas, and a recommendation that never looked there can miss a cheaper seller for the same item.

- Compare the exact variant, size and colour on the comparison site. A cheaper price for a different variant is a different offer, so name the variant difference instead of presenting it as a saving on the chosen item.

- Verify an aggregator price on the seller page before ranking it first. Confirm stock, delivery cost and arrival date there, because the comparison listing alone does not prove the delivered total.

- Price a bundle against buying the parts separately, including accessories the product needs but the box does not include, such as a memory card, microphone or extra battery. Compare usable totals inside the budget, and name which bundle parts the user can skip for now.

## Keep each payment attempt separate

- Track every Pay now submission as its own attempt, with its payment method and what was verified about that attempt alone.

- State a verified result only for the attempt it covers. A first attempt checked against order history with no order found says nothing about a later attempt, so never carry "no duplicate risk" forward to the next submission.

- Hold one steady account of the uncertainty. When a later attempt is unverified, say plainly that it may have placed the order and that this is not yet known, and keep saying that until evidence settles it.

- Verify before any retry. Check the merchant account order history first and the order confirmation email second, and treat a missing email as a hint rather than proof.

- Direct no new payment until that check is done. Switching payment method, reopening the checkout and buying in the user's own browser all count as retries.

- Promise a payment method only after the checkout shows it. Wallet buttons such as Apple Pay depend on the browser and device, so prepare the checkout and report the methods actually visible before telling the user their chosen one is ready.

## Hand the purchase to the user's own browser

- Give direct product page links for the exact items and variants, never product names to search for. A store search on an exact name can still return thousands of near matches.

- Treat a promo code and total verified in one browser session as session specific. The same code can fail in another session through a different regional store, account state or cart contents, so present the total as what to check for rather than a promise it will reproduce.

- When the user reports the code or total does not reproduce, ask once for the total and error their screen shows, or a screenshot, and troubleshoot from that. Do not re-promise the earlier total sight unseen.

- Repeat the order history check in the handoff itself when an earlier attempt is unverified, before the links and code, so the safe order of steps survives the move between browsers.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Hintaopas](https://hintaopas.fi/) for comparing Finnish retailer prices for the same product. Carry the exact model and variant into `browser.browse`, then verify the lowest offers on the seller pages before ranking them.

## Alternatives for better results

- Prefer finishing in the prepared checkout when the user can take it over, since its cart, code and total are already verified there. Move to the user's own browser only when they choose it or the prepared checkout cannot complete.
