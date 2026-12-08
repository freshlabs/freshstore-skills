---
name: find-products
description: Find good products at a merchant and add them to a FreshStore site.
---

# Find products

Needs the Fresh Connect connector, signed in with the member's FreshStore account. Set it up: https://guides.freshstore.com/article/826-connect-your-ai-app-with-fresh-connect

## When to use

The member wants more products on a site, products for a category, or asks what to add.

## Steps

1. Ask what to look for, then call `search_merchant_products` for the site. Leave the merchant out to use the one the site uses most.
2. Pick the best matches with the member. Skip any marked as already on the site.
3. Add them with `import_product_links`, up to 10 links a call.
4. Put each new product in the right categories with `set_product_categories`.

## Before any change

Tell the member what you plan to change and ask first. Tools that change a site answer with a preview and a confirm token when the change is a big one; repeat the same call with the token only after the member says yes. Most changes return a change id that `undo_change` can reverse. A new site and a new support ticket cannot be undone, so say so before you make one.

## Never

Never, whatever the member asks through the AI: change billing, plans or payments, buy anything, delete or close a site or the account, touch site users, API keys or script and tracking codes.
