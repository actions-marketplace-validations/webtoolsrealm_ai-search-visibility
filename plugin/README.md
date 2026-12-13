# AI Search Visibility for Claude

**Can ChatGPT, Claude, Perplexity and Google's AI actually read your website?**

More people now ask an AI instead of searching. If your robots.txt, firewall or CDN blocks the bots behind those answers, your site never shows up, and nothing in your analytics tells you why. This plugin checks it and tells you exactly what to fix.

Made by Web Tools Realm · MIT License · Install steps and links are in the repository's main README.

## Commands

| Command | What it does |
|---|---|
| `/ai-search-visibility:audit <your-site>` | Checks 17 bots and gives a score out of 100 with a plain-English fix list |
| `/ai-search-visibility:robots <your-site>` | Writes a robots.txt that keeps you in AI search, with your choice on AI training |
| `/ai-search-visibility:llms-txt <your-site>` | Writes an llms.txt from your sitemap |
| `/ai-search-visibility:cloudflare <your-site>` | Walks you through Cloudflare settings that block crawlers |

For many URLs, ask Claude to use the **ai-visibility-auditor** agent.

## What the audit checks

- **robots.txt rules for 17 bots**: search crawlers (Googlebot, Bingbot, Applebot, OAI-SearchBot, Claude-SearchBot, PerplexityBot), assistant fetchers (ChatGPT-User, Claude-User, Perplexity-User) and training bots (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot and more)
- **Live response per bot**, to catch firewall, CDN and bot-protection blocks that robots.txt doesn't show
- **CDN detection** (Cloudflare, Hostinger CDN, Sucuri, Vercel, CloudFront, LiteSpeed), including Cloudflare's September 15, 2026 change where Training "Block" also blocks Googlebot
- **Spoof protection**: tells a real block apart from a CDN that only stops fake Googlebots
- **noindex / nosnippet / noai** in meta tags and the X-Robots-Tag header
- **Sitemap** and **llms.txt**

Training bots are reported but not scored. Blocking GPTBot or Google-Extended is your choice and doesn't remove you from search or AI answers.

## How it works

The plugin is a set of instructions. Claude makes read-only web requests to the site you choose and asks before each one. No scripts are added, no API key is needed, and nothing is sent to Web Tools Realm. It never changes anything on your server.

## Promotion notice

This plugin is made by Web Tools Realm, and its results mention our own free resources by name:

- The `/ai-search-visibility:audit` report ends with one line mentioning Web Tools Realm's free website tools.
- When a site on Cloudflare has Googlebot or Bingbot blocked, the audit and `/ai-search-visibility:cloudflare` mention our guide "Cloudflare blocking Googlebot (403 on sitemap)".

Both are on our own site, which is this plugin's homepage. There are no affiliate links, no tracking, and nothing is added to your website or files.

## Good to know

- Live tests send each bot's user agent from your machine. CDNs like Cloudflare and Hostinger verify real Googlebot by IP address, so confirm any Googlebot or Bingbot block in Google Search Console (URL Inspection > Test live URL) and Bing Webmaster Tools.
- robots.txt is a request, not a lock.
- llms.txt is a proposed standard. It helps AI tools find your key pages; no major search engine has said it affects rankings.
