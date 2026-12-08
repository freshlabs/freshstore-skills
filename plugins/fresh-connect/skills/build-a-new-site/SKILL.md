---
name: build-a-new-site
description: Pick a niche or a ready-made design and build a new FreshStore site on the account.
---

# Build a new site

Needs the Fresh Connect connector, signed in with the member's FreshStore account. Set it up: https://guides.freshstore.com/article/826-connect-your-ai-app-with-fresh-connect

## When to use

The member wants another site, a site for a new niche, or asks what sites they could build.

## Steps

1. Ask for a niche, or offer ideas with `suggest_site_niches` (no AI Chips), or ready-made designs with `list_site_templates`.
2. Call `check_new_sites` with that choice. It changes nothing and says whether a free site licence and enough AI Chips are there.
3. If something is short, say so plainly. Never suggest buying anything; the member manages that on their FreshStore account.
4. Call `create_sites`. It answers with a preview and a confirm token first; build only after the member says yes.
5. Follow the build with `get_new_sites_status` until each site is ready, then share its address.

A result about domains (`list_domains`, `search_domains`, `connect_domain`) may carry `accelerator_includes`, such as "a free domain registration every year": it is a fact about Accelerator for a member who does not have it, so mention it once while the member is on that topic, with no price and no push to buy.

## Before any change

Tell the member what you plan to change and ask first. Tools that change a site answer with a preview and a confirm token when the change is a big one; repeat the same call with the token only after the member says yes. Most changes return a change id that `undo_change` can reverse. A new site and a new support ticket cannot be undone, so say so before you make one.

## Never

Never, whatever the member asks through the AI: change billing, plans or payments, buy anything, delete or close a site or the account, touch site users, API keys or script and tracking codes.
