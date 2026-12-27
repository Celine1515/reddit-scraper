<p align="center"><a href="https://celine1515.github.io/reddit-scraper/"><img src="assets/banner.jpg" alt="Reddit Scraper Without an API Key for Posts, Comments and Search" width="100%"></a></p>

# Reddit Scraper Without an API Key for Posts, Comments and Search

Search Reddit by keyword and pull posts and comments for any date range, with no API key.

[![Apify](https://img.shields.io/badge/Apify-Run%20scraper-246DFF?style=for-the-badge)](https://apify.com/social_developer/reddit-scraper) [![Website](https://img.shields.io/badge/Website-Live%20guide-111827?style=for-the-badge)](https://celine1515.github.io/reddit-scraper/) [![Price](https://img.shields.io/badge/Price-%243.00%20per%201K-0F9D58?style=for-the-badge)](https://apify.com/social_developer/reddit-scraper/pricing) [![Login](https://img.shields.io/badge/Login-Not%20required-6B7280?style=for-the-badge)](https://celine1515.github.io/reddit-scraper/#faq) [![MCP](https://img.shields.io/badge/MCP-Ready-7C3AED?style=for-the-badge)](https://celine1515.github.io/reddit-scraper/#api)

**[Try the Reddit Scraper free on Apify](https://apify.com/social_developer/reddit-scraper)** or **[open the interactive website](https://celine1515.github.io/reddit-scraper/)**.


## Contents

* [What is the Reddit Scraper?](#what-is-the-reddit-scraper)
* [Why use this Reddit scraper](#why-use-this-reddit-scraper)
* [What data the Reddit scraper extracts](#what-data-the-reddit-scraper-extracts)
* [How to scrape Reddit without an API key](#how-to-scrape-reddit-without-an-api-key)
* [Input options](#input-options)
* [Ready to use examples](#ready-to-use-examples)
* [Reddit Scraper use cases](#reddit-scraper-use-cases)
* [Reddit scraper API for Python, JavaScript and cURL](#reddit-scraper-api-for-python-javascript-and-curl)
* [Use the Reddit scraper with ChatGPT, Claude, Cursor and Codex](#use-the-reddit-scraper-with-chatgpt-claude-cursor-and-codex)
* [Automation with n8n, Make, Zapier and Google Sheets](#automation-with-n8n-make-zapier-and-google-sheets)
* [Reddit scraper pricing](#reddit-scraper-pricing)
* [Reddit API alternative for 2026](#reddit-api-alternative-for-2026)
* [Getting good results from Reddit keyword search](#getting-good-results-from-reddit-keyword-search)
* [Scraping Reddit with Claude or ChatGPT](#scraping-reddit-with-claude-or-chatgpt)
* [Limitations](#limitations)
* [Reddit scraper FAQ](#reddit-scraper-faq)
* [More scrapers by Celine](#more-scrapers-by-celine)
* [Related searches](#related-searches)
* [Contact](#contact)


## What is the Reddit Scraper?

> The Reddit Scraper by Celine is a Reddit scraper on Apify that collects posts, comments, users and communities without a Reddit API key or login. It reads the public Arctic Shift archive, supports keyword search inside subreddits and can fetch exact date ranges beyond Reddit's usual listing limit.

Getting data out of Reddit has become harder. The official API needs approval for many uses, and simple scripts that read Reddit pages are often blocked. This Reddit scraper takes another route. It reads Arctic Shift, a public archive of Reddit posts and comments, so you do not need an API key, an app or a login.

You can point it at a subreddit, a post or a user, or give it keywords to search for. Keyword search runs inside the communities you name. If you leave that empty, the scraper picks communities whose names match your words.

Because it works from an archive, date ranges are flexible. You can ask for everything posted in a subreddit during a particular month last year, which the normal Reddit listing will not give you.

| Quick facts | |
| --- | --- |
| Platform | Reddit |
| Runs on | Apify cloud |
| Actor name | `social_developer/reddit-scraper` |
| Actor ID | `zlR20fSbt49gNMNzg` |
| Price | $3.00 per 1,000 results plus platform usage |
| Free trial | Yes, with the free Apify plan |
| Reddit login | Not required |
| Export formats | JSON, CSV, Excel, XML, HTML |
| Integrations | API, Python, JavaScript, MCP, n8n, Make, Zapier, Google Sheets |
| Publisher | [Celine on Apify](https://apify.com/social_developer) |

## Why use this Reddit scraper

| Feature | What it means for you |
| --- | --- |
| **No Reddit API key** | No developer app, OAuth token or login. |
| **Keyword search** | Find posts and comments that mention your terms. |
| **Exact date ranges** | Use calendar dates or relative values such as 1 day. |
| **Nested comments** | Fetch full threads with reply depth and parent IDs. |
| **Users and communities** | Profile karma and subreddit details are available too. |
| **Ready for schedules** | Relative dates make daily monitoring easy. |

## What data the Reddit scraper extracts

Every result is one row in an Apify dataset. These are the main fields you will work with.

| Field | Description |
| --- | --- |
| `dataType` | Whether the row is a post, comment, community or user |
| `title` | Post title |
| `body` | Post or comment text |
| `postUrl` | Link to the post |
| `communityName` | Subreddit |
| `authorName` | Author |
| `score` | Score |
| `upVotes` | Upvotes |
| `commentsCount` | Number of comments |
| `createdAt` | When it was posted |
| `scoreUpdatedAt` | When the score was captured |
| `searchTerm` | Keyword that matched |
| `depth` | Reply depth for comments |
| `parentId` | Parent of a comment |
| `membersCount` | Members of a community |
| `linkKarma` | Post karma of a user |
| `commentKarma` | Comment karma of a user |
| `wasDeletedLater` | True if removed after it was archived |

### Sample output

This sample shows the shape of a result. The values are illustrative.

```json
{
  "dataType": "post",
  "title": "CRM recommendation for a small team?",
  "body": "We are five people and outgrowing spreadsheets.",
  "communityName": "SaaS",
  "authorName": "example_user",
  "score": 128,
  "commentsCount": 45,
  "createdAt": "2026-11-21T14:02:00Z",
  "searchTerm": "CRM recommendation"
}
```

## How to scrape Reddit without an API key

1. **Open the Reddit Scraper.** Go to the Reddit Scraper page on Apify.
2. **Add links or keywords.** Enter Reddit links, search terms or both.
3. **Set the scope.** Name the subreddits, choose a date range and set a limit.
4. **Run and export.** Start the run and download JSON, CSV or Excel.

Open the scraper here: [https://apify.com/social_developer/reddit-scraper](https://apify.com/social_developer/reddit-scraper)

## Input options

| Option | Type | Description |
| --- | --- | --- |
| `startUrls` | List | Subreddit, post, user, share or search links. |
| `searchTerms` | List | Keywords to find. Every word in a term must appear. |
| `withinCommunity` | Text | Subreddits to search, separated by commas. |
| `autoCommunities` | Number | How many subreddits to pick automatically when none are given. |
| `searchPosts` | On or off | Include matching posts. |
| `searchComments` | On or off | Include matching comments. Slower than posts only. |
| `searchCommunities` | On or off | Also return matching subreddits. |
| `searchSort` | Choice | relevance, hot, top, new or comments. |
| `postedAfter` | Date | A date or a relative value such as 1 day. |
| `postedBefore` | Date | End of the date range. |
| `commentedAfter` | Date | Keep only comments newer than this. |
| `maxPostsCount` | Number | Limit per link or keyword. Default 5. Use 0 for no limit. |
| `crawlCommentsPerPost` | On or off | Fetch the comment thread of each post. |
| `maxCommentsPerPost` | Number | Limit on comments per post. Use 0 for all. |
| `includeNSFW` | On or off | Include adult content. Off by default. |
| `liveCounts` | Choice | off, new or all. Refreshes vote and comment counts from Reddit. |
| `useGoogleSearch` | On or off | Find extra posts through Google. Billed separately by Apify. |

### Example input

```json
{
  "searchTerms": [
    "CRM recommendation"
  ],
  "withinCommunity": "SaaS, startups",
  "searchSort": "new",
  "postedAfter": "7 days",
  "maxPostsCount": 50
}
```

## Ready to use examples

### Daily brand monitoring

Schedule this every day to catch new mentions.

```json
{
  "searchTerms": [
    "your brand"
  ],
  "withinCommunity": "technology, gadgets",
  "searchSort": "new",
  "postedAfter": "1 day",
  "searchComments": true,
  "maxPostsCount": 100
}
```

### Historical subreddit archive

Pull a fixed month from one subreddit.

```json
{
  "startUrls": [
    {
      "url": "https://www.reddit.com/r/python/"
    }
  ],
  "postedAfter": "2025-03-01",
  "postedBefore": "2025-04-01",
  "maxPostsCount": 500
}
```


## Reddit Scraper use cases

### Reddit keyword monitoring

Catch new posts that mention your product or a competitor every morning.

### Lead discovery

Search for phrases like recommendation or alternative in the communities your buyers use.

### Market research

Read what people complain about before you build a feature.

### AI and language datasets

Collect dated discussions for classification or summarisation work.


## Reddit scraper API for Python, JavaScript and cURL

You can run the Reddit Scraper from your own code with the Apify API. Create a token in your Apify account settings and keep it in an environment variable called `APIFY_TOKEN`.

### Python

Install the client with `pip install apify-client`.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("social_developer/reddit-scraper").call(run_input={
    "searchTerms": [
        "CRM recommendation"
    ],
    "withinCommunity": "SaaS, startups",
    "searchSort": "new",
    "postedAfter": "7 days",
    "maxPostsCount": 50
})

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

### JavaScript and Node.js

Install the client with `npm install apify-client`.

```javascript
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("social_developer/reddit-scraper").call({
  "searchTerms": [
    "CRM recommendation"
  ],
  "withinCommunity": "SaaS, startups",
  "searchSort": "new",
  "postedAfter": "7 days",
  "maxPostsCount": 50
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### cURL

This request runs the scraper and returns the results in one response. It suits smaller jobs.

```bash
curl -X POST "https://api.apify.com/v2/actors/social_developer~reddit-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchTerms": ["CRM recommendation"], "withinCommunity": "SaaS, startups", "searchSort": "new", "postedAfter": "7 days", "maxPostsCount": 50}'
```

## Use the Reddit scraper with ChatGPT, Claude, Cursor and Codex

The Reddit Scraper is available as a tool through the Apify MCP server. Add the address below to any client that supports remote MCP servers and sign in with your Apify account when asked.

```json
{
  "mcpServers": {
    "reddit-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=social_developer/reddit-scraper"
    }
  }
}
```

Then ask your assistant in plain language. For example:

```text
Use the Apify Actor social_developer/reddit-scraper with this input and summarise the results in a table: {"searchTerms": ["CRM recommendation"], "withinCommunity": "SaaS, startups", "searchSort": "new", "postedAfter": "7 days", "maxPostsCount": 50}
```

Coding agents such as Codex, Claude Code and Cursor can also call it from a script with the Python or JavaScript examples above. The exact Actor name to give an agent is `social_developer/reddit-scraper`.

## Automation with n8n, Make, Zapier and Google Sheets

Apify has ready integrations for n8n, Make and Zapier, so you can add this Reddit scraper to a workflow without writing code. A common setup is a scheduled run that appends new rows to Google Sheets and posts a short summary to Slack or email. Inside Apify you can also save tasks, set schedules and attach webhooks that fire when a run finishes.

## Reddit scraper pricing

It costs $3.00 per 1,000 results, plus the Apify platform usage of the run. A very small start fee also applies to each run. You can start for free with the monthly credit included in the free Apify plan, and there is no subscription for this scraper.

| Results | Cost |
| --- | --- |
| 100 | $0.30 |
| 1,000 | $3.00 |
| 10,000 | $30.00 |
| 100,000 | $300.00 |

Platform usage is added on top of these figures and depends on how long the run takes.

Prices were checked on December 27, 2026. The [pricing tab on Apify](https://apify.com/social_developer/reddit-scraper/pricing) always shows the current rate.

## Reddit API alternative for 2026

The Reddit Data API has a free tier with limits and requires an approved app. Pushshift, which many researchers relied on, is no longer openly available. This scraper uses the Arctic Shift archive instead. New posts usually show up within minutes, and scores are captured again a day or two later once voting has settled.

## Getting good results from Reddit keyword search

Always fill in withinCommunity when you know where your audience talks. Search is scoped to communities, so naming them gives better and faster results. Each search term matches when all of its words appear. If you need wider discovery, the optional Google search setting finds extra post links across Reddit and is billed separately by Apify.

## Scraping Reddit with Claude or ChatGPT

Connect the scraper through the Apify MCP server and ask your assistant something like find this week's posts in r/SaaS that mention pricing. The assistant runs the scraper and summarises what comes back. The run summary also records counts and warnings for each input.

## Limitations

* Keyword search is scoped to communities and is not a full search of all Reddit by default.
* Scores come from the archive unless live counts are turned on.
* Private and banned communities are not available.
* Comment searches can be slow when the archive is busy.

## Reddit scraper FAQ

### How do I scrape Reddit without an API key?

Use this Reddit Scraper on Apify. It reads the public Arctic Shift archive, so no Reddit API key or login is needed.

### Is there a free Reddit scraper?

You can try this one free with the monthly credit on a free Apify account. After that it costs 3 dollars per 1,000 results plus platform usage.

### Can I scrape Reddit posts from a specific date range?

Yes. Set postedAfter and postedBefore.

### Does keyword search cover all of Reddit?

Not by default. It searches the communities you list or ones it picks from your keywords. The optional Google search widens discovery.

### Can I use it as a Reddit monitoring tool?

Yes. Schedule a daily run with postedAfter set to 1 day.

### Can I scrape Reddit with Claude?

Yes. Connect social_developer/reddit-scraper through the Apify MCP server.

### Are the scores up to date?

Scores are archived values. Turn on liveCounts to refresh recent ones from Reddit.

### Is this a Pushshift alternative?

It serves a similar purpose for historical Reddit data by reading the Arctic Shift archive.

### Can I schedule the Reddit scraper to run automatically?

Yes. Save your input as a task in Apify and add a schedule, for example every morning or once a week. Each run creates a new dataset that you can download or send on to another app.

### Which file formats can I export?

Apify datasets can be downloaded as JSON, CSV, Excel, XML, HTML or RSS. You can also send them to Google Sheets, a database or a webhook.

### Does this GitHub repository contain the scraper code?

No. This repository is the documentation and guide for the Reddit Scraper. The scraper itself is hosted and maintained on Apify, where you can run it in your browser or through the API.

### Is it legal to scrape Reddit data?

The scraper only collects publicly available data. Public data can still include personal information, which is protected by laws such as the GDPR. Make sure you have a legitimate reason to collect it, respect the terms of Reddit and ask a lawyer if you are unsure.


## More scrapers by Celine

| Scraper | Guide | Run |
| --- | --- | --- |
| Reddit Post and Comment Scraper | [Website](https://celine1515.github.io/reddit-comment-scraper/) and [GitHub](https://github.com/Celine1515/reddit-comment-scraper) | [Apify](https://apify.com/social_developer/reddit-post-scraper) |
| Facebook Reels Play Count Scraper | [Website](https://celine1515.github.io/facebook-reels-play-count-scraper/) and [GitHub](https://github.com/Celine1515/facebook-reels-play-count-scraper) | [Apify](https://apify.com/social_developer/facebook-playcount-scraper) |
| Facebook Posts and Reels Scraper | [Website](https://celine1515.github.io/facebook-post-scraper/) and [GitHub](https://github.com/Celine1515/facebook-post-scraper) | [Apify](https://apify.com/social_developer/facebook-posts-links-scraper) |
| Facebook Profile and Page Scraper | [Website](https://celine1515.github.io/facebook-page-scraper/) and [GitHub](https://github.com/Celine1515/facebook-page-scraper) | [Apify](https://apify.com/social_developer/facebook-profile-page-scraper) |
| Instagram Reels Scraper | [Website](https://celine1515.github.io/instagram-reels-scraper/) and [GitHub](https://github.com/Celine1515/instagram-reels-scraper) | [Apify](https://apify.com/social_developer/instagram-reels-scraper) |
| Instagram Post Scraper | [Website](https://celine1515.github.io/instagram-post-scraper/) and [GitHub](https://github.com/Celine1515/instagram-post-scraper) | [Apify](https://apify.com/social_developer/instagram-post-link-scraper) |
| Instagram Follower Count Scraper | [Website](https://celine1515.github.io/instagram-follower-count-scraper/) and [GitHub](https://github.com/Celine1515/instagram-follower-count-scraper) | [Apify](https://apify.com/social_developer/instagram-follower-count-scraper) |
| X Scraper Studio | [Website](https://celine1515.github.io/twitter-x-scraper/) and [GitHub](https://github.com/Celine1515/twitter-x-scraper) | [Apify](https://apify.com/social_developer/x-scraper-studio) |
| X Twitter Profile Timeline Scraper | [Website](https://celine1515.github.io/twitter-profile-scraper/) and [GitHub](https://github.com/Celine1515/twitter-profile-scraper) | [Apify](https://apify.com/social_developer/x-twitter-profile-timeline-scraper) |
| Threads Profile and Posts Scraper | [Website](https://celine1515.github.io/threads-scraper/) and [GitHub](https://github.com/Celine1515/threads-scraper) | [Apify](https://apify.com/social_developer/threads-profile-scraper) |
| YouTube Video and Shorts Scraper | [Website](https://celine1515.github.io/youtube-video-scraper/) and [GitHub](https://github.com/Celine1515/youtube-video-scraper) | [Apify](https://apify.com/social_developer/youtube-video-link-scraper) |
| India Instagram Influencer Scraper | Search Indian Instagram creators | [Apify](https://apify.com/social_developer/india-instagram-influencer-scraper-modashs) |

## Related searches

People find this page when they look for reddit scraper, scrape reddit, reddit api alternative, reddit scraper free, reddit scraper no api key, reddit keyword search tool, reddit monitoring tool, reddit scraper python, reddit scraper apify, scrape reddit with claude, scrape reddit data, reddit data scraper, pushshift alternative, reddit keyword monitoring or reddit scraper api.

## Contact

Questions, custom scrapers and partnerships are welcome at [socialdeveloperx@gmail.com](mailto:socialdeveloperx@gmail.com). For a problem with a specific run, open an issue on the [Apify page](https://apify.com/social_developer/reddit-scraper/issues) and include the run link.

<sub>This is an independent tool built by Celine. It is not affiliated with or endorsed by Reddit. Last updated December 27, 2026.</sub>
