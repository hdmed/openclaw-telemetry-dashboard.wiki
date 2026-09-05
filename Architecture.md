# Architecture

> 🇫🇷 Version française · 🇬🇧 [English](#english)

## FR
### Flux
OpenClaw Gateway → collect.ps1 (deterministe) → telemetry/*.js → index.html

### Historique horaire immortel
`hourly-history.jsonl` : upsert fusionnel par max par champ, jamais purge, reecriture complete triee a chaque collecte (idempotent, sans BOM).

### Stats cumulees
`stats-aggregates.json` garde lastAggregatedTs : seules les entrees strictement posterieures sont ajoutees → totaux globaux jamais decroissants.

### i18n
i18n/{lang}.js injectes par <script src> (compatible file://). Attributs data-i18n / data-i18n-html + helper t(key, vars). Langue en localStorage.

## EN
### Flow
OpenClaw Gateway → collect.ps1 (deterministic) → telemetry/*.js → index.html

### Immortal hourly history
`hourly-history.jsonl`: merge upsert by max per field, never purged, full sorted rewrite at each collection (idempotent, BOM-free).

### Cumulative stats
`stats-aggregates.json` keeps lastAggregatedTs: only strictly newer entries are added → global totals never decrease.

### i18n
i18n/{lang}.js injected via <script src> (works over file://). data-i18n / data-i18n-html attributes + t(key, vars) helper. Language in localStorage.