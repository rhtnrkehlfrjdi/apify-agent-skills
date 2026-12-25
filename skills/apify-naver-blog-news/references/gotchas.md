# Gotchas & Cost Guardrails — `apify-naver-blog-news`

## Live Pricing & Cost Control

Check the Actor's **Pricing** tab on Apify Store (<https://apify.com/ydududu/naver-blog-news-scraper>) or live metadata via `apify actors info` before quoting exact totals, as tier pricing can change with notice.

- `item-scraped` bills once per unique blog post or news article collected from search or verified `directUrls`.
- `content-enriched` bills at most once per item when non-empty body text or non-empty news comments are retrieved, even if both `includeFullContent` and `includeNewsComments` are enabled together.
- `apify-actor-start`, Key-Value Store `RUN_SUMMARY`, out-link-only articles, `m.entertain`/`m.sports` vertical shells, rejected URLs, and deleted direct posts are not billed for `content-enriched` (and invalid/404 direct URLs skip `item-scraped` too).

## Bounded REST Run & `RUN_SUMMARY`

Use REST with `?maxTotalChargeUsd=` when you need a strict spend ceiling (requires `APIFY_TOKEN` exported in your shell):

```bash
RUN_DATA=$(curl -sS -X POST \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.apify.com/v2/acts/ydududu~naver-blog-news-scraper/runs?waitForFinish=60&maxTotalChargeUsd=0.25" \
  -d '{"queries":["닥터지 레드 블레미쉬"],"sources":["blog","news"],"maxItemsPerQuery":5,"includeFullContent":true,"proxyConfiguration":{"useApifyProxy":false}}')

STATUS=$(printf '%s' "$RUN_DATA" | jq -r '.data.status')
if [ "$STATUS" = "SUCCEEDED" ]; then
  KV_ID=$(printf '%s' "$RUN_DATA" | jq -r '.data.defaultKeyValueStoreId')
  curl -sS -H "Authorization: Bearer $APIFY_TOKEN" \
    "https://api.apify.com/v2/key-value-stores/${KV_ID}/records/RUN_SUMMARY"
fi
```

## Common Pitfalls

### Chaining `naver-seo-aeo-tracker` citations

Filter `aiSources[].cleanUrl` strictly to HTTPS `blog.naver.com`, `m.blog.naver.com`, or `n.news.naver.com` before sending them to `directUrls` (with `queries: []`). Passing external press domains causes them to be recorded under `RUN_SUMMARY.directRejected`.

### News comments vs blog comments

Naver blocks unauthenticated blog comment APIs (`code 3300`) and abolished comments on entertainment and sports articles in 2020. Skip `cbox5` expectations on those rows and treat `commentCountTotal: null` as platform policy rather than zero reader interest.

### Credentials stay out of URLs

Read credentials only from `APIFY_TOKEN` or `apify login`. Never pass `?token=...` in URLs or commit secrets to a repository.
