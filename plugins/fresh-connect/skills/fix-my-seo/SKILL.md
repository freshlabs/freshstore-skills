---
name: fix-my-seo
description: Find pages on a FreshStore site with missing SEO text and fill it in.
---

# Fix my SEO

Needs the Fresh Connect connector, signed in with the member's FreshStore account. Set it up: https://guides.freshstore.com/article/826-connect-your-ai-app-with-fresh-connect

## When to use

The member asks to improve SEO, fix meta titles or descriptions, or get more search traffic from existing pages.

## Steps

1. Run `site_audit` for the site and read the missing meta section.
2. Read each page with `get_content` and write a meta title and meta description in the site's language. Keep titles short and specific.
3. Show the member a few examples first.
4. Save them with `bulk_update_text`. A large batch answers with a confirm token first.
5. Give the member the change id: `undo_change` reverses the whole batch, as long as nobody edited those pages since.

## Before any change

Tell the member what you plan to change and ask first. Tools that change a site answer with a preview and a confirm token when the change is a big one; repeat the same call with the token only after the member says yes. Most changes return a change id that `undo_change` can reverse. A new site and a new support ticket cannot be undone, so say so before you make one.

## Never

Never, whatever the member asks through the AI: change billing, plans or payments, buy anything, delete or close a site or the account, touch site users, API keys or script and tracking codes.
