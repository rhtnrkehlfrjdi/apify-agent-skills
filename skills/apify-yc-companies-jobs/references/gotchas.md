# Gotchas & Cost Guardrails — `apify-yc-companies-jobs`

## Live Pricing & Cost Control

Check the Actor's **Pricing** tab on Apify Store (<https://apify.com/ydududu/yc-companies-jobs-scraper>) or live metadata via `apify actors info` before quoting exact totals, as tier pricing can change with notice.

- `company-scraped` bills once per unique startup returned from Algolia, `yc-oss`, or verified `companySlugs`.
- `company-enriched` bills at most once per startup when SSR founder/job enrichment succeeds (`founders[]` and `jobPostings[]`).
- `apify-actor-start`, Key-Value Store `YC_JOBS` and `YC_SUMMARY`, invalid slugs, and 404 direct lookups are unbilled.

## Async REST Run, Poll & `YC_JOBS`

Use REST with `?waitForFinish=60&maxTotalChargeUsd=` for large cohorts that can run past 60 seconds (requires `APIFY_TOKEN` exported in your shell):

```bash
START=$(curl -sS -X POST \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.apify.com/v2/acts/ydududu~yc-companies-jobs-scraper/runs?waitForFinish=60&maxTotalChargeUsd=0.25" \
  -d '{"query":"AI","batches":["F26","W25"],"onlyHiring":true,"maxCompanies":25,"includeFoundersAndJobs":true,"proxyConfiguration":{"useApifyProxy":false}}')

RUN_ID=$(printf '%s' "$START" | jq -r '.data.id')
STATUS=$(printf '%s' "$START" | jq -r '.data.status')
while [ "$STATUS" = "READY" ] || [ "$STATUS" = "RUNNING" ]; do
  POLL=$(curl -sS -H "Authorization: Bearer $APIFY_TOKEN" \
    "https://api.apify.com/v2/actor-runs/${RUN_ID}?waitForFinish=60")
  STATUS=$(printf '%s' "$POLL" | jq -r '.data.status')
done

if [ "$STATUS" = "SUCCEEDED" ]; then
  KV_ID=$(curl -sS -H "Authorization: Bearer $APIFY_TOKEN" \
    "https://api.apify.com/v2/actor-runs/${RUN_ID}" | jq -r '.data.defaultKeyValueStoreId')
  curl -sS -H "Authorization: Bearer $APIFY_TOKEN" \
    "https://api.apify.com/v2/key-value-stores/${KV_ID}/records/YC_JOBS"
fi
```

## Common Pitfalls

### Shorthand 4-season batch codes

YC runs four seasons (`W`/`Winter`, `X`/`Sp`/`Spring`, `S`/`Summer`, `F`/`Fall`). Both shorthand (`F26`, `X25`) and full names (`Fall 2026`) are normalized automatically; multiple values in `batches` combine with `OR`, while separate facets (`batches` + `industries` + `onlyHiring`) combine with `AND`.

### Launch-date sorting

The Actor pairs `sortBy: "launch_date"` with `relevancyStrictness=0` so Algolia does not silently drop recent cohort launches behind virtual replica relevancy cutoffs.

### Credentials stay out of URLs

Read credentials only from `APIFY_TOKEN` or `apify login`. Never pass `?token=...` in URLs or commit secrets to a repository.
