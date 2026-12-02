# URLMatcher for Gemini

Audit technical SEO, check page titles and headings, find broken links and internal link opportunities, analyze Google Search Console performance, and review redirects and site migrations.

[Setup for Gemini](#setup) · [URLMatcher](https://urlmatcher.com/)

## Questions to try

| Task | Prompt |
| --- | --- |
| Review on-page issues | Which pages have a missing title or H1 in my latest crawl? Show their URLs. |
| Fix broken links | Which URLs returned a 404, and which pages link to them? |
| Improve internal links | Find a page with few inlinks and show a relevant source passage where I could add a link. |
| Investigate search performance | Compare this page’s clicks, impressions and average position over the last two complete months. |
| Check a migration | Show the affected URLs and redirect findings from my saved migration check. |

Crawl questions use a completed URLMatcher crawl. For search performance, connect the site's Google Search Console property in URLMatcher. A new crawl or link analysis may use your account allowances.

## Setup

This setup is for adults in the United States using Gemini in English with a personal Google Account and History enabled. Add the custom app on the web. Once connected, it can also be used in the mobile app.

1. Open [Connected Apps in Gemini](https://gemini.google.com/apps) in your browser. Under **Custom apps**, choose **Add a custom app**.
2. Enter the URLMatcher server URL below and follow the sign-in flow. Use the URLMatcher account that owns your test project.
3. In a new Gemini chat, select the connected app with **@**. Ask “Which URLMatcher projects can I access?” and confirm that your test project appears.

```text
https://api.urlmatcher.com/functions/v1/mcp
```

**Verification status:** The hosted endpoint and its OAuth discovery metadata are reachable. A completed Gemini sign-in and project lookup on an eligible US account are still pending.

[Google’s custom app instructions](https://support.google.com/gemini/answer/17209137?hl=en) · [Gemini Developer Mode](https://developers.google.com/connected-apps/mcp/dev-mode)

[URLMatcher](https://urlmatcher.com/) · [Open your projects](https://app.urlmatcher.com) · [Support](https://urlmatcher.com/contact) · [Privacy](https://urlmatcher.com/privacy) · [Terms](https://urlmatcher.com/terms)
