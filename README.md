# weighttrack-oauth

Static redirect page for WeightTrack's Withings OAuth callback, served via
GitHub Pages.

- `index.html` — the OAuth redirect landing page (fallback UI).
- `.well-known/assetlinks.json` — Android App Links verification so the
  WeightTrack app intercepts the https callback and opens directly.

Callback URL registered with Withings:
`https://mackohacko.github.io/weighttrack-oauth/`
