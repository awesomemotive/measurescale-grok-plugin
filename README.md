# MeasureScale

Get clear SEO and marketing answers from your Google Search Console, Google Analytics 4 and Google Ads data, right in your editor's chat. Ask a question in plain words and MeasureScale shows what changed, why it matters and what to work on next.

Grow organic traffic:
- Ranking opportunities. Find queries ranking just outside the top positions and score each one by the extra clicks a better position could bring, based on your own click-through rates.
- Keyword cannibalization. See the queries where several of your pages compete with each other, so you can choose the page that should rank.
- Content decay. Find the pages losing search clicks or analytics sessions, see the size of each drop, and learn whether your site as a whole is growing, stable or decaying.
- Ranking changes and forecasts. Compare positions between two periods and project your search traffic forward with a confidence rating.

Catch changes early:
- Traffic anomalies. Spot the days when Google Search clicks or impressions moved outside their normal range for that weekday, with the size of each spike or drop.
- Trend shifts. Pinpoint the dates your search traffic settled at a new level and see which shifts line up with a published Google ranking update.

Prove the value of search:
- Search clicks joined with conversions. Line up each landing page's search clicks with its GA4 engagement, key events and revenue.
- Query value. Estimate the conversion value each search query brings in, so you can put a number on your SEO work.

Measure AI search:
- AI assistant traffic. See how many visits AI assistants and AI search engines send to your site, assistant by assistant.
- Conversational queries. Track how your search queries shift toward questions and conversational phrasing.

Get more from Google Ads:
- Campaign performance. Compare campaigns with the previous period and find search terms that spend without converting.
- Impression share and budget pace. See whether each campaign loses impressions to budget or to rank, and how spend is pacing.
- Paid and organic together. Line up the search terms you pay for with the queries you already rank for, and see how ad spend and total results move together.

Keep every site healthy:
- Indexing status. Look up the Google index status of any page on your sites.
- On-page SEO checks. Review titles, meta descriptions, headings and canonical tags.
- Quick actions. Submit a sitemap, verify a site, add a GA4 annotation or key event, or export results to a new Google Sheet when you ask.

Everyday reports are ready too: top queries and pages, devices, countries, branded and non-branded searches, GA4 overviews, key events, ecommerce, funnels, and portfolio summaries across all your sites.

Who it is for: site owners, marketers, SEO specialists, content teams and agencies who want fast, reliable answers from their own search and analytics data, without digging through dashboards.

How it works: sign in to MeasureScale and connect the Google account that manages your Search Console sites and GA4 properties. Add Google Ads whenever you like. You approve each permission on Google's own screen, and MeasureScale works only with the properties your Google account can access. Google Ads reports are read only, so your campaigns, budgets and settings stay exactly as you set them.

## Try asking

- Which of my pages are losing search traffic, and by how much?
- Which keywords are close to page one, and how many clicks could they bring?
- How much of my website traffic comes from AI assistants?

## Plans

The Free plan covers Search Console and Google Analytics 4 on one site, with no card needed. Google Ads and more sites start with the Pro plan. See <https://measurescale.com/pricing>.

## Set up

1. Install this plugin from the marketplace.
2. The first time you ask a MeasureScale question, sign in to MeasureScale, or create an account, and approve access.
3. In MeasureScale, connect the Google account that manages your Search Console sites and GA4 properties. Google Ads is optional.

To add the server by hand instead, put this in `~/.cursor/mcp.json` for all your projects, or in `.cursor/mcp.json` for one project:

```json
{
  "mcpServers": {
    "measurescale": { "url": "https://mcp.measurescale.com/mcp" }
  }
}
```

Setup guide and troubleshooting: <https://docs.measurescale.com/getting-started/ai-client-setup/>

## What this plugin contains

This plugin contains one thing: a reference to the MeasureScale server at `https://mcp.measurescale.com/mcp`. It has no rules, skills, commands, agents, hooks or scripts, and it runs nothing on your computer. Everything happens on the MeasureScale server after you sign in.

Privacy policy: <https://measurescale.com/privacy>
Terms of service: <https://measurescale.com/terms>

## Support

Contact the MeasureScale team at <https://measurescale.com/contact>.
