# 🗺️ Dashboard commercial — Carte de France live

## Objectif

Une carte géante (mur ou écran) avec :
- Les villes où tu as des commerciaux (avec photos)
- Le bilan mensuel de qui apporte le plus
- KPIs en temps réel

---

## Setup recommandé (2h, gratuit)

**Stack** : Airtable (données) + Looker Studio (carte) → affiché plein écran sur une TV/écran mural.

### Étape 1 — Airtable (30 min)

Crée une base avec **3 tables** :
- `Villes` : nom, lat/long, photo (upload), commercial assigné
- `Commerciaux` : nom, photo, ville, objectif mensuel
- `Deals` : date, ville, commercial, type (société / auto-entrepreneur), montant OPCO, statut

### Étape 2 — Looker Studio (1h, gratuit)

Connecte Airtable → crée 1 page avec :
- 🗺️ **Carte de France** (widget Geo Chart natif) avec bulles dont la taille = nombre de deals du mois
- 📊 **Top commerciaux** du mois (bar chart)
- 🏆 **Top villes** du mois (leaderboard)
- 📈 **Évolution mois par mois**
- Filtres : mois, commercial, type société

URL plein écran sur une TV → **dashboard mural live qui s'actualise tout seul**.

---

## Alternatives selon ton goût

| Outil | Pour qui | Prix | Force |
|---|---|---|---|
| **Looker Studio + Airtable** ⭐ | Toi maintenant | Gratuit | Le plus rapide à monter, rendu pro |
| **Felt.com** | Si tu veux du beau | Gratuit-15€ | Carte ultra design, photos de villes en pins |
| **Power BI** | Si tu connais Excel | Gratuit | Maps avancées, drill-down |
| **kepler.gl** | Si tu veux du 3D bluffant | Gratuit | Carte 3D animée façon film |
| **Notion Gallery + cover images** | Vue très visuelle | Gratuit | Photos villes en grille, simple |

**Mon pick** : Looker Studio + Airtable. Tu peux livrer ça toi-même cet après-midi.

---

## Math du scaling — 100-200 SDR

À cette échelle, tu n'es plus un OF, **tu es une PME industrielle**.

### Organisation territoriale
- **8-10 régions** avec **1 manager régional** chacune
- **15-25 SDR par région** (selon densité économique)
- **1 head of sales** au-dessus
- **2-3 ops/data** pour CRM et reporting

### Stack obligatoire

| Brique | Outil | Coût/mois |
|---|---|---|
| **CRM** | HubSpot Sales Hub Pro ou Pipedrive Power | 90-150 €/SDR |
| **Téléphonie** | Aircall, Ringover ou Kavkom | 30-50 €/SDR |
| **Sales engagement** | Lemlist, Outreach, La Growth Machine | 60-120 €/SDR |
| **Database B2B** | Pharow, Kaspr, Societeinfo | 100-300 €/SDR |
| **Visio démo** | Zoom + Modjo (call recording) | 50 €/SDR |

**Coût stack par SDR** : ~350-700 €/mois.
Pour 150 SDR → **53k-105k €/mois** rien qu'en outils.

### Ratios à monitorer
- **Coût d'acquisition client (CAC)** doit rester < 30% du CA OPCO du 1er deal
- **Ramp-up SDR** : 3 mois avant productivité pleine
- **Churn SDR** moyen : 25-35%/an dans le secteur formation/B2B → recrutement permanent
- **Quota mensuel par SDR** : 15-25 sociétés signées (réaliste sur formation OPCO)

### Math de viabilité
- 150 SDR × 20 deals/mois = **3000 deals/mois** ✅
- À **1200 €/deal moyen × 30% marge** = 360 € marge × 3000 = **1,08 M€ marge brute/mois**
- Coût force commerciale (salaires + variables + outils + management) ≈ **600-800 k€/mois**
- **Profit opé brut estimé** : 280-480 k€/mois

C'est viable **si** tu maintiens un taux de delivery (formateurs dispos, pas de retard SIRET, sessions remplies) > 85%.

### Le vrai goulot d'étranglement
Ce n'est PAS la vente. C'est :
1. **Trouver assez de formateurs auto-entrepreneurs qualifiés** sur chaque thématique
2. **Tenir Qualiopi** à cette échelle (audits, traçabilité de 3000 dossiers/mois)
3. **Gérer les rejets OPCO** (5-10% des dossiers) → équipe back-office dédiée
