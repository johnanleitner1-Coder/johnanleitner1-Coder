# John Anleitner — Independent Developer

I'm an independent software developer. This profile hosts a small personal
project that uses the **Google Ads API** for **read-only keyword research**.

## Keyword Demand Research Tool (personal, single-user)

A small Python script I use only for myself, to understand audience search
demand for the topics I make short-form video content about (faith / ministry),
in my local area (metro Detroit).

**What it does**
- Calls a single Google Ads API service — `KeywordPlanIdeaService.GenerateKeywordIdeas` — **read-only**.
- For a fixed list of seed keywords, retrieves average monthly search-volume
  ranges and competition, geo-targeted to metro Detroit, English language.
- Writes the results to a local JSON file on my own machine for my own analysis.

**What it does NOT do**
- No campaign, budget, bidding, or account-management operations. No
  mutate / create / update / delete calls of any kind.
- Does not access or manage any other advertiser's account — it runs against
  my own Google Ads account only.
- Not a product, service, or SaaS. Not distributed, sold, or offered to any
  third party. No retrieved data is shared, published, or transmitted to anyone.

**How I use the output**
The keyword volumes help me decide which short-form videos to create for my own
social media. It's personal content-planning research — I don't run ads.

**Scope:** My own Google Ads account only — not an agency, and not a tool built
for other advertisers.

**API service used:** Keyword Planning (read-only) · **Access requested:** Google Ads API Basic access

Contact: johnanleitner1@gmail.com
