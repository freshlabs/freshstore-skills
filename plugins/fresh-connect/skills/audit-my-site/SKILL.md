---
name: audit-my-site
description: Check a FreshStore site for problems and list what to fix first.
---

# Audit my site

Needs the Fresh Connect connector, signed in with the member's FreshStore account. Set it up: https://guides.freshstore.com/article/826-connect-your-ai-app-with-fresh-connect

## When to use

The member asks what is wrong with their site, why it is not doing well, or what to fix next.

## Steps

1. Find the site with `list_sites` if the member did not give its id.
2. Run `site_audit` for the site: dead offers, broken images, duplicate products, empty menu categories, thin pages, missing SEO text and missing alt text.
3. Run `get_site_health` for the same site.
4. Combine both into one short list, most important first: dead offers and broken images, then missing SEO text and thin pages, then the rest.
5. Ask the member which fixes to make. Change nothing until they say which. The other skills in this pack handle the fixes.

## Before any change

Tell the member what you plan to change and ask first. Tools that change a site answer with a preview and a confirm token when the change is a big one; repeat the same call with the token only after the member says yes. Most changes return a change id that `undo_change` can reverse. A new site and a new support ticket cannot be undone, so say so before you make one.

## Never

Never, whatever the member asks through the AI: change billing, plans or payments, buy anything, delete or close a site or the account, touch site users, API keys or script and tracking codes.
