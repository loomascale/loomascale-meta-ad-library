# Meta Ad Library MCP plugin by LoomaScale

`loomascale-meta-ad-library` is a Meta Ad Library MCP plugin for Grok Build. It searches the public
Meta Ad Library (formerly the Facebook Ad Library) through LoomaScale, which retrieves it from
SearchApi (searchapi.io). Use it to find a competitor's Facebook Page and read the Facebook and
Instagram ads it runs in a country: text, headlines, images, videos and calls to action, plus the
reach Meta discloses for ads delivered in the EU and UK. You do not need an ad account.
It also includes the Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads tools and
the Google sources for when you connect your own accounts; nothing needs to be connected for
public ad research.

The plugin connects your AI assistant to the LoomaScale MCP server at `https://api.loomascale.com/mcp/adlibrary` and
ships skills that tell the model how to use its tools.

Choose the plugin’s first suggested prompt or ask “Help me get started with LoomaScale” to check your connections and see a snapshot of your last 30 days. See the [getting-started skill](skills/getting-started/SKILL.md).

## What can the Meta Ad Library MCP plugin do?

- Finds a competitor's Facebook Page by brand, company or Page name
- Lists a competitor's Facebook and Instagram ads in one country, with text, headline, call to action, links, carousel cards, images and videos
- Reads the payer, selected audience and accounts reached that Meta publishes for ads delivered in the EU and UK
- Compares the same competitor's public Google ads, and its TikTok ads in Europe
- Public library data has no budgets, spend, bids, targeting interests or conversions
- Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads audits, GA4 and the other Google sources in the same plugin, with campaign changes applied only after your approval

## Example prompts

- "Show my competitor's active Facebook and Instagram ads from the Meta Ad Library."
- "Compare the offers and calls to action in the Meta ads of my two main competitors in Germany."
- "What Facebook and Instagram ads is Gymshark running in the UK, and how many accounts did they reach?"

## How do I set up the Meta Ad Library MCP plugin?

You need a [LoomaScale](https://loomascale.com) account on a trial or a paid plan; the
Free plan does not include competitor ad research ([plans](https://loomascale.com/pricing)).
No ad account needs to be connected.

Sign in through your browser when your assistant asks; no API key, Meta app or developer token is needed.
Step-by-step setup is in the
[LoomaScale setup guide for Claude Code, Codex, Cursor and Grok Build](https://github.com/loomascale/agent-plugin).

## Skills

These are the all-in plugin's skills, shared as is.

| Skill | What it covers |
|---|---|
| [`getting-started`](skills/getting-started/SKILL.md) | Check connections and plan access, see a 30-day snapshot and choose a single-source audit, a cross-source comparison or public competitor research. |
| [`competitor-ad-research`](skills/competitor-ad-research/SKILL.md) | Analyze competitors' public Google Ads and Meta Ads creatives, messaging, offers, calls to action and disclosed landing pages, with source links and coverage limits. |
| [`cross-source-insights`](skills/cross-source-insights/SKILL.md) | Explain marketing performance using relevant connected Google Ads, Meta Ads (Facebook Ads and Instagram Ads), TikTok Ads, LinkedIn Ads, Reddit Ads, Google Analytics 4 (GA4), Google Tag Manager (GTM), Google Search Console (GSC), Google Merchant Center (GMC) and Google Business Profile (GBP) evidence. |
| [`loomascale`](skills/loomascale/SKILL.md) | Work with connected LoomaScale integrations for Google Ads, Meta Ads (Facebook Ads and Instagram Ads), TikTok Ads, LinkedIn Ads, Reddit Ads, Google Analytics 4 (GA4), Google Tag Manager (GTM), Google Search Console (GSC), Google Merchant Center (GMC) and Google Business Profile (GBP). |
| [`ads-performance-audit`](skills/ads-performance-audit/SKILL.md) | Run a deep, read-only audit of connected advertising accounts using LoomaScale MCP tools. |
| [`budget-pacing`](skills/budget-pacing/SKILL.md) | Check ad budget pacing and plan reallocation across connected Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads accounts with LoomaScale. |
| [`conversion-tracking-audit`](skills/conversion-tracking-audit/SKILL.md) | Audit the path from ad click to conversion with LoomaScale across Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Reddit Ads, Google Analytics 4 (GA4) and Google Tag Manager (GTM). |
| [`creative-performance`](skills/creative-performance/SKILL.md) | Analyze ad creative performance in connected Meta Ads, TikTok Ads, LinkedIn Ads and Google Ads accounts with LoomaScale. |
| [`gbp-local-seo-report`](skills/gbp-local-seo-report/SKILL.md) | Report local SEO performance for a connected Google Business Profile (GBP) with LoomaScale. |
| [`gbp-profile-audit`](skills/gbp-profile-audit/SKILL.md) | Audit a connected Google Business Profile (GBP) location with LoomaScale for incomplete or outdated details and rank the optimization opportunities. |
| [`gbp-review-management`](skills/gbp-review-management/SKILL.md) | Analyze Google reviews on a connected Google Business Profile (GBP) with LoomaScale, draft a personalized owner reply to each one and publish a reply only after the user approves its exact text. |
| [`performance-review`](skills/performance-review/SKILL.md) | Review paid campaign performance in connected Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads accounts with LoomaScale. |
| [`scheduled-checks`](skills/scheduled-checks/SKILL.md) | Run a recurring check of connected Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads accounts with LoomaScale and report only when something is wrong. |
| [`seo-content-audit`](skills/seo-content-audit/SKILL.md) | Audit organic search and content performance with LoomaScale using Google Search Console (GSC) and Google Analytics 4 (GA4). |
| [`waste-audit`](skills/waste-audit/SKILL.md) | Find wasted ad spend in connected Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads or Reddit Ads accounts with LoomaScale and rank it by money at risk. |

## What can the LoomaScale MCP server change in my accounts?

Depending on the connected platform and granted permissions, these tools can:

- Create, update, activate, pause, and delete advertising campaigns and related resources.
- Change advertising budgets and bidding strategies, which may affect actual advertising spend.
- Create, modify, and publish tracking configurations.
- Create, update, and delete supported analytics and marketing resources.
- Publish business profile updates and replies to customer reviews.

## Questions

### What is the Meta Ad Library?

The Meta Ad Library is Meta's public, searchable collection of ads running on Facebook,
Instagram and its other apps. It was called the Facebook Ad Library before. Anyone can search it by
advertiser and country without an ad account.

### Do I need a Meta Ads account?

No. The tools read the public library, not your account. You sign in to LoomaScale and allow
access; nothing else is connected. Each lookup counts as one task against your LoomaScale
allowance, and it never counts toward the ad-account allowance.

### Where does the data come from?

From Meta's public [Ad Library](https://www.facebook.com/ads/library/), retrieved through SearchApi
(searchapi.io), a third-party search data provider, with LoomaScale's own SearchApi account.
LoomaScale does not call Meta's API for these lookups. Coverage and retention follow Meta's own rules.

### Can it show a competitor's spend or best-performing ads?

No. The library does not reveal budgets, bids, targeting interests or conversions for ordinary ads,
and how long an ad has run does not prove it is profitable. For ads delivered in the EU and UK, Meta
publishes reach and the selected audience. An empty result does not prove a competitor is not
advertising.

### Can it change my campaigns?

Library research only reads public data. Once you connect your own ad accounts in LoomaScale, the same plugin can audit them and change campaigns, but only after you approve each change in chat; new campaigns start paused.

### Do I need this if I already use another LoomaScale plugin?

No. `loomascale-meta-ad-library` uses the same server and tools as the [Google, Meta and TikTok Ad Library plugin](https://github.com/loomascale/agent-plugin/tree/main/plugins/grok/loomascale-adlibrary) and nearly the same tools as the [all-in-one Google Ads and Meta Ads MCP plugin](https://github.com/loomascale/agent-plugin/tree/main/plugins/grok/loomascale). The difference is its focus: it leads with Facebook and Instagram ads. Use one of them, not several.

## How does authentication work?

The plugin holds no credentials. The server uses OAuth 2.1 with PKCE and dynamic client
registration: the client finds the authorization server from the first `401`, registers
itself, opens the browser for consent, and stores the token. The consent screen asks you
to sign in and allow access; it does not ask you to connect an ad account.

Network endpoints:

- `https://api.loomascale.com/mcp/adlibrary`: MCP server (Streamable HTTP)
- `https://api.loomascale.com/oauth/authorize`, `/oauth/token`, `/oauth/register`: OAuth 2.1 and dynamic client registration
- `https://api.loomascale.com/.well-known/oauth-authorization-server` and `/.well-known/oauth-protected-resource`: discovery metadata
- `https://loomascale.com/oauth-consent`: sign-in and consent screen

Part of [LoomaScale MCP plugins for Cursor and other AI assistants](https://github.com/loomascale/agent-plugin), built by
[LoomaScale](https://loomascale.com). LoomaScale is an independent product, not affiliated with or endorsed by Google, Meta, TikTok, LinkedIn or Reddit.
[Privacy](https://loomascale.com/privacy), [terms](https://loomascale.com/terms),
[contact](https://loomascale.com/contact). MIT licensed.

This repository is generated from
[loomascale/agent-plugin](https://github.com/loomascale/agent-plugin). Please open issues and pull requests there.
