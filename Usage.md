# Usage

> 🇫🇷 Version française · 🇬🇧 [English](#english)

## FR
- **Header** : bouton ⟳ Synchroniser · badge de mode · badge de fraicheur · selecteur 🌐 (FR/EN/ES/ZH)
- **Filtre de periode** : 1h / 6h / 24h / 7j / tout
- **Graphiques** : hero horaire (immortel) · tokens dans le temps · repartition par modele
- **Journal** : pagine par 50 (tache / action / agent / modele / duree / tokens / etat)

### Regles de purge
| Donnee | Retention |
|---|---|
| journal.js | 7 jours, 400 actions max |
| history.jsonl | 30 jours |
| stats-aggregates.json | **jamais purge** |
| hourly-history.jsonl | **jamais purge** |

### i18n
Selecteur 🌐 dans le header (persiste en localStorage). FR · EN · ES · ZH.

## EN
- **Header**: Sync button · refresh mode badge · freshness badge · 🌐 selector (FR/EN/ES/ZH)
- **Period filter**: 1h / 6h / 24h / 7d / all
- **Charts**: hourly hero (immortal) · tokens over time · distribution by model
- **Journal**: paginated by 50 (task / action / agent / model / duration / tokens / state)

### Purge rules
| Data | Retention |
|---|---|
| journal.js | 7 days, 400 actions max |
| history.jsonl | 30 days |
| stats-aggregates.json | **never purged** |
| hourly-history.jsonl | **never purged** |

### i18n
🌐 selector in header (persisted in localStorage). FR · EN · ES · ZH.