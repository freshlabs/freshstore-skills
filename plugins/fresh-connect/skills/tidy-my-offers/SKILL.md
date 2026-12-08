---
name: tidy-my-offers
description: Find dead or out of stock offers on a FreshStore site and clean them up.
---

# Tidy my offers

Needs the Fresh Connect connector, signed in with the member's FreshStore account. Set it up: https://guides.freshstore.com/article/826-connect-your-ai-app-with-fresh-connect

## When to use

The member asks about broken buy buttons, out of stock products, or a site losing clicks.

## Steps

1. Run `site_audit` for the site and read the dead offers section.
2. Call `refresh_offers` so the site checks its out of stock offers again.
3. For what is still dead, propose a fix: find new offers for a product with `find_offers`, or switch off products with no live offer using `bulk_update_products`.
4. Make only the changes the member agrees to. Changes that need a confirm answer with a token first.
5. Give the member the change id so `undo_change` can reverse it.

## Before any change

Tell the member what you plan to change and ask first. Tools that change a site answer with a preview and a confirm token when the change is a big one; repeat the same call with the token only after the member says yes. Most changes return a change id that `undo_change` can reverse. A new site and a new support ticket cannot be undone, so say so before you make one.

## Never

Never, whatever the member asks through the AI: change billing, plans or payments, buy anything, delete or close a site or the account, touch site users, API keys or script and tracking codes.
