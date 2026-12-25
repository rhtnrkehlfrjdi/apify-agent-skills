# Gotchas & Cost Guardrails — `apify-substack-newsletter`

## Live Pricing & Cost Control

Check the Actor's **Pricing** tab on Apify Store (<https://apify.com/ydududu/substack-newsletter-scraper>) or live metadata via `apify actors info` before quoting exact totals, as tier pricing can change with notice.

- `post-scraped` bills once per unique post collected from archives, leaderboards, or direct `postUrls`.
- `post-enriched` bills at most once per post when substantial body text/Markdown or non-empty comments are retrieved (comments are bundled with no per-comment surcharge).
- `apify-actor-start`, `PUBLICATION_SUMMARY`, rejected/invalid URLs, HTTP errors, and `paywalled_empty`/`paywalled_teaser` stubs skip `post-enriched` when comments are also disabled or empty (if `includeComments: true` returns non-empty comments, `post-enriched` bills once for the comments).

## Bounded REST Run & `PUBLICATION_SUMMARY`

Use REST with `?maxTotalChargeUsd=` when you need a strict ceiling (requires `APIFY_TOKEN` exported in your shell):

```bash
RUN_DATA=$(curl -sS -X POST \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.apify.com/v2/acts/ydududu~substack-newsletter-scraper/runs?waitForFinish=60&maxTotalChargeUsd=0.20" \
  -d '{"leaderboardCategory":"technology","leaderboardRanking":"paid","maxPublications":3,"maxPostsPerPublication":3,"includeFullContent":false,"proxyConfiguration":{"useApifyProxy":false}}')

STATUS=$(printf '%s' "$RUN_DATA" | jq -r '.data.status')
if [ "$STATUS" = "SUCCEEDED" ]; then
  KV_ID=$(printf '%s' "$RUN_DATA" | jq -r '.data.defaultKeyValueStoreId')
  curl -sS -H "Authorization: Bearer $APIFY_TOKEN" \
    "https://api.apify.com/v2/key-value-stores/${KV_ID}/records/PUBLICATION_SUMMARY"
fi
```

## Common Pitfalls

### Substantial preview vs teaser-only paywall

Some paid Substack posts expose thousands of words publicly before the paywall gate, whereas others truncate `body_html` to a short ellipsis stub. The Actor bills `post-enriched` only when substantial unlocked text (or reader comments) is actually returned; short stubs set `enrichError: "paywalled_teaser"` and clear `bodyMarkdown`/`bodyText`.

### Leaderboard fan-out multiplies post counts

Combining `leaderboardCategory` with high `maxPublications` and `maxPostsPerPublication` scales total `post-scraped` events multiplicatively (`publications * posts`). Start with `includeFullContent: false` to shortlist newsletters before pulling full bodies.

### Credentials stay out of URLs

Read credentials only from `APIFY_TOKEN` or `apify login`. Never pass `?token=...` in URLs or commit secrets to a repository.
