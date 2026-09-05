# FAQ

> 🇫🇷 Version française · 🇬🇧 [English](#english)

## FR
**Le TDB affiche des zeros partout ?** → Lancez collect.bat une fois, ou copiez sample-data/* dans telemetry/.

**Graphiques vides ?** → Chart.js vient d'un CDN : verifiez la connexion. KPI + tableaux restent actifs.

**Changer la langue ?** → Dropdown 🌐 dans le header.

**Automatiser ?** → configure.ps1 -Mode taskScheduler (0 token) ou openclawCron.

**Totaux qui baissent apres purge ?** → Non : stats-aggregates.json est incremente avant toute purge.

**Modele local pour le cron ?** → Oui : payload.model = ollama/qwen3.5:0.8b avec params.thinking:false.

## EN
**TDB shows zeros everywhere?** → Run collect.bat once, or copy sample-data/* into telemetry/.

**Empty charts?** → Chart.js comes from a CDN: check connection. KPIs + tables stay active.

**Change language?** → 🌐 dropdown in the header.

**Automate?** → configure.ps1 -Mode taskScheduler (0 tokens) or openclawCron.

**Totals drop after purge?** → No: stats-aggregates.json is incremented before any purge.

**Local model for cron?** → Yes: payload.model = ollama/qwen3.5:0.8b with params.thinking:false.