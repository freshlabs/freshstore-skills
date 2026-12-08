---
name: write-this-weeks-articles
description: Plan and schedule a week of articles on a FreshStore site with Article Factory.
---

# Write this week's articles

Needs the Fresh Connect connector, signed in with the member's FreshStore account. Set it up: https://guides.freshstore.com/article/826-connect-your-ai-app-with-fresh-connect

## When to use

The member wants new articles written over the coming days, a content plan, or more posts on a site.

## Steps

1. Call `get_article_factory` for the site to see whether a run is going and what a new run would cost in AI Chips.
2. Call `keyword_ideas` with the site's niche as the seed, and pick topics that fit the site and are not already covered.
3. Show the member the topics, the dates and the cost in AI Chips.
4. Start the run with `article_factory`. It answers with a preview and a confirm token first; send the same call with the token only after the member says yes.
5. Articles are written on their dates as drafts or scheduled posts. `article_factory` can stop, edit or resume the run later.

## Before any change

Tell the member what you plan to change and ask first. Tools that change a site answer with a preview and a confirm token when the change is a big one; repeat the same call with the token only after the member says yes. Most changes return a change id that `undo_change` can reverse. A new site and a new support ticket cannot be undone, so say so before you make one.

## Never

Never, whatever the member asks through the AI: change billing, plans or payments, buy anything, delete or close a site or the account, touch site users, API keys or script and tracking codes.
