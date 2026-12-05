# Fresh Connect by FreshStore

Fresh Connect links your FreshStore account to your AI assistant, so you can work on your affiliate sites by asking.

Sign in with your FreshStore account. Your assistant then sees only the sites on that account.

What you can do:

- List your sites and see each one at a glance, with its Site Health warnings and what it suggests doing next.
- Find products, articles, pages and categories, and read any of them in full.
- See site stats: visits, top pages, clicks to merchants and the most clicked products. Totals only, never single visitors.
- Edit titles, text and SEO fields, publish or unpublish a product or article, and set a product's categories. Every edit returns a change id, so you can undo it.
- Write new articles. They are saved as unpublished drafts for you to check.
- Add products from shop links, up to 10 at a time.

Fresh Connect cannot delete anything, and it never touches billing, plans or payment details. Each site has a daily limit on changes. Reading and editing sites needs an active FreshStore plan; any FreshStore account can sign in and check its status.

## Connect

- Server address: `https://my.freshstore.com/mcp` (streamable HTTP)
- Sign-in: OAuth 2.1 with your FreshStore account. Your app registers itself; there is no key to paste.
- Guide: https://guides.freshstore.com/article/826-connect-your-ai-app-with-fresh-connect
- Kiro: [Add to Kiro](https://kiro.dev/launch/mcp/add?name=fresh-connect&config=%7B%22url%22%3A%20%22https%3A//my.freshstore.com/mcp%22%2C%20%22disabled%22%3A%20false%2C%20%22autoApprove%22%3A%20%5B%5D%7D)
- Gemini CLI: `gemini extensions install https://github.com/freshlabs/freshstore-skills`
- Hermes (from the next Hermes stable release): `hermes plugins install fresh-connect`, then `hermes mcp login fresh-connect`

## What this package does

This package holds configuration only. It runs no local code. Every tool call goes to my.freshstore.com, which logs the tool, the site, the result and the time taken, and keeps the before and after values of each change so you can undo it. It does not receive your conversation with the assistant. Privacy: https://www.freshstore.com/privacy-policy#fresh-connect

Write tools (edit, publish or unpublish, set categories, new article drafts, add products) change your live sites. The package marks the server untrusted, so Hermes asks before a write runs.

## Privacy and support

- Privacy policy: https://www.freshstore.com/privacy-policy#fresh-connect
- Support: team@freshstore.com
