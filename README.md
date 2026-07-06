[Apify Store Ranking Radar](https://apify.com/taroyamada/apify-store-ranking-radar?fpr=data)

# Apify Store Ranking Radar

Monitor Apify Store search results by platform keyword and identify Actor opportunities with demand, pricing room, and manageable maintenance risk.

## What It Does

The actor queries the official Apify Store API for search terms such as `youtube transcript`, `reddit keyword monitor`, and `meta ad library`. It returns ranked Actor rows with user counts, monthly active users, pricing model, categories, and an opportunity score.

This is designed for Actor developers who want to decide what to build next without manually checking Store pages every day.

## Input

- `searches`: Platform or use-case search terms.
- `sortBy`: Store sort modes: `relevance`, `popularity`, `newest`, `lastUpdate`.
- `maxResultsPerSearch`: Number of rows per search/sort pair.
- `pricingModel`: Optional filter.
- `minUsers30Days`: Filter out low-activity rows.
- `includeUnrunnableActors`: Include actors excluded from automatically runnable Store search.
- `dryRun`: Emit sample rows without calling the Store API.

## Output

Each row includes:

- `search`
- `sortBy`
- `rank`
- `slug`
- `title`
- `totalUsers`
- `totalUsers30Days`
- `totalRuns`
- `pricingModel`
- `primaryPriceUsd`
- `opportunityScore`
- `maintenanceHint`
- `url`
- `scrapedAt`

## Pricing

Recommended launch pricing:

- `apify-actor-start`: default `$0.00005`
- `apify-default-dataset-item`: `$0.001` per Store actor row
- Future opportunity report event: `$0.03` per summary report

The actor uses the official Apify Store API, so hosting cost should remain low. Keep platform usage bundled into PPE pricing for transparent Store presentation.

## Local Run

```
npm test
npm start
```

The default input uses `dryRun: true`.