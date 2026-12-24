# Recovery Status — 2026-12-24

## Confirmed infrastructure
- Cloudflare Worker scripts exist: sales-ai-api, sales-ai-api-staging, sales-ai-philgeps-staging.
- The staging D1 database is sales-ai-core-staging-20261215 (EU jurisdiction).
- A Cloudflare D1 SQL export was successfully generated earlier; its signed download URL is temporary.
- Railway project Sellmate AI exists in the staging environment, but has no service or deployment yet.
- TinyFish is connected in ChatGPT, but the Cloudflare Worker has no confirmed TinyFish API integration.

## Data snapshot from the previous audit
- Buyers: 1,435
- Suppliers: 674
- Demand signals: 2,029
- Matches: 4,259 (many stale)
- Brokers: 0
- Broker assignments: 0
- Verification reviews: pending evidence

These are historical audit counts, not a fresh live query.

## Blockers
1. The replacement GitHub repository is public. Keep proprietary code, exports and secrets out until it is private.
2. The Cloudflare account is at its 10-database D1 limit; a separate recovery database cannot currently be created.
3. Cloudflare R2 is not enabled on the account, so it cannot be used as a backup vault.
4. No Railway service or deployment has been created; there is no verified application build to deploy yet.

## Next recovery steps
- Retrieve exact Worker modules and binding metadata from Cloudflare.
- Download and preserve the D1 export in a private location.
- Make the GitHub repository private before importing source.
- Rebuild/verify the application, then create the Railway service and deploy to staging.
