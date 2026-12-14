# AI Fuel Scout

Static web app for discovering no-card free AI providers, signing in, testing API keys in the browser, and exporting `fuel_<provider>.json` drop files (with expiration dates) for downstream AI worker pools.

## User Instructions

1. **Search for Free-Tier AI Providers**
   - Open the app in your browser.
   - Use the search bar to filter **Free Forever** or **Limited-Time** providers (all curated for no credit card / no download).
   - Use the **Link Checker** if you want to verify a promotion page doesn't require a card or download.
2. **Grab an API Key**
   - Click a provider, then click **Open official sign-up / key page**.
   - Sign in on the provider's site, create your free API key, and paste it into the key box.
   - Click **Test connection** to verify the key works.
3. **Save the JSON Pack**
   - Click **Save to My Pool** (or **Save as unverified** if the provider blocks browser CORS).
   - Download the generated `fuel_<provider>.json` pack (includes `provider`, `base_url`, `models`, `daily_token_cap`, `rpm_limit`, `expires_at`, and `api_key_ref`).
4. **Load into Your Orchestrator**
   - Drop or import `fuel_<provider>.json` into your orchestrator of choice so it can add the provider and its expiration date to your free worker pool.

## Per-User Hiding (Browser Storage / Cookies)
- Yes: hiding a provider after you select and download it is stored **locally in your browser** (`localStorage` or a browser cookie on your device).
- Because it is stored per-browser, **you** won't see that provider again on your device, while **other users** on their own browsers will still see the full list.
