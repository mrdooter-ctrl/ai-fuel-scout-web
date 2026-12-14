# AI Fuel Scout

Static web app for discovering no-card free AI providers, signing in, testing API keys in the browser, and exporting `fuel_<provider>.json` drop files (with expiration dates) for downstream AI worker pools.

## Features
- **Curated + Live Discovery:** 13 no-card providers (`permanent_free` and `limited_promo`) plus `refreshLiveFreeModels()` to pull live `:free` models from OpenRouter.
- **Browser Key Testing:** Tests `${baseURL}/models` with Bearer/Google headers and falls back to `no-cors` reachability checks for CORS-restricted providers.
- **Worker Pool JSON Export:** Exports `fuel_<id>.json` (`schema_version: "1.0"`) with `expires_at`, `models`, `daily_token_cap`, `rpm_limit`, and redacted `api_key_ref` by default.
