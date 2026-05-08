# 🤖 Automatiser la création SIRET des formateurs

## Le contexte

Tu vends de la formation OPCO via tes commerciaux. Pour livrer, tu as besoin de **formateurs en auto-entreprise** qui te facturent. Plus la création de leur micro-entreprise est rapide, plus tu déclenches le CA OPCO vite.

C'est un modèle **100% légal** et très répandu. Mais y'a 3 pièges majeurs.

---

## ⚠️ Les 3 pièges à anticiper

### 1. Salariat déguisé / requalification URSSAF

Si ton formateur :
- N'a **que toi** comme client
- Suit **tes** méthodes/horaires/contenu imposés
- Ne peut pas refuser de missions

→ URSSAF requalifie en CDI = **rappel cotisations 3 ans + pénalités + travail dissimulé**. Sanction lourde côté OF (jusqu'à 45 000 € / 3 ans prison pour le dirigeant).

**Mitigation** : contrat de prestation béton + autonomie réelle + idéalement plusieurs clients pour le formateur.

### 2. Qualiopi obligatoire pour OPCO

Pas de **certification Qualiopi** = **0 € de financement OPCO**. Non négociable depuis 2022.
- Coût audit : 1 500-3 000 € (initial) + suivi 18 mois
- Délai : 3-6 mois préparation
- Organismes : AFNOR, Bureau Veritas, ISQ

### 3. Tu ne peux PAS créer la micro à leur place

La signature finale Guichet Unique = **FranceConnect+ personnel** du formateur. Légalement non délégable. Mais tu peux pré-remplir 95% du dossier et ne leur laisser que l'auth finale (2 minutes).

---

## 🥇 La solution la plus simple : White-label avec Shine/Indy/Legalstart

Le moins de dev, déployable en 3 jours.

### Le flow

```
[Tally form]                       Le formateur remplit :
   nom, prénom, naissance, NIR,    nom, email, tel, adresse
   adresse, NAF souhaité (85.59A)
        ↓ webhook
[Make.com / n8n]
   - validation BAN (adresse)
   - check API Sirene (pas déjà SIRET)
   - génération PDF contrat presta + mandat
        ↓
[Yousign] signature contrat formateur (1 click)
        ↓
[API Partner Shine Pro / Legalstart B2B]
   POST avec données pré-remplies → crée le dossier en brouillon
        ↓
[SMS + Email au formateur]
   "Clique ici pour finaliser ta création (2 min)"
   → lien profond vers son dossier pré-rempli
        ↓
[Formateur s'authentifie FranceConnect+ → signe → soumet]
        ↓
[Webhook Shine/Legalstart] → "SIRET attribué"
        ↓
[Update CRM → activation formateur → 1ère mission planifiée]
```

### Partenaires à contacter cette semaine

| Partenaire | Programme B2B | Contact |
|---|---|---|
| **Shine Pro Partners** | API + co-branding + commission | partners@shine.fr |
| **Legalstart B2B** | API formalités + white-label | b2b@legalstart.fr |
| **Indy Partner** | Création + compta intégrée | partenariats@indy.fr |
| **Propulse by CA** | API CA + 24h SIRET | propulse@credit-agricole.fr |

Demande : **API access + tarif au volume + webhook SIRET delivered + co-branding**.

### Coûts
- Form Tally Pro : 29€/mois
- Make.com : 9-29€/mois
- PDFMonkey : 24€/mois
- Yousign Starter : 25€/mois
- Partenariat Shine Pro / Indy : **gratuit pour eux** (commission selon partenaire)

**Total : ~80-150€/mois**, coût par création : **0-39€**.

---

## 🥈 La solution avancée : API mandataire INPI directe

Pour volume 50+ créations/mois.

### Setup
1. **EC partenaire** (Dougs, Indy, ou indépendant) crée son **compte mandataire INPI** (code mandataire EC)
2. Tu intègres l'**API Guichet Unique INPI** (OAuth via compte mandataire)
3. Doc : `inpi.fr/sites/default/files/2025-06/documentation%20technique%20API%20formalit%C3%A9s_v4.0.pdf`

### Coûts
- Setup initial : 5-10 j-h dev
- API INPI : **gratuite**
- EC mandataire : 20-40€/dossier OU forfait mensuel
- Coût marginal par création : ~3-5€

---

## 🎯 Ma reco honnête

**Maintenant** : Voie 1 avec **Shine Pro Partners**.
- Opérationnel en 1 semaine
- Test sur 10-20 formateurs
- Mesure conversion + délai
- Si volume > 50/mois → bascule en Voie 2

---

## 📋 Checklist cette semaine

- [ ] Email à `partners@shine.fr` + `b2b@legalstart.fr` aujourd'hui
- [ ] Brouillon Tally avec : état civil, parents, NIR, adresse, RIB, NAF
- [ ] Compte Make.com créé + scénario vide nommé "SIRET Onboarding"
- [ ] Template PDFMonkey "Contrat presta formateur"
- [ ] Identifier les 3 prochains formateurs à onboarder pour pilote

---

## ⚠️ Le truc qui va casser ton flow (anticipe)

**~15-20% des formateurs n'ont pas Identité Numérique La Poste** ou FranceConnect+. C'est le principal blocker.

**Solutions** :
- Email auto préparatoire 48h avant : *"Active ton Identité Numérique : `lidentitenumerique.laposte.fr` (5 min en bureau de poste)"*
- Fallback : signature avec **certificat eIDAS qualifié** chez Yousign Identity (sans déplacement, ~15€)

---

## 🎯 Codes NAF pour formateurs OPCO

- **85.59A** — Formation continue d'adultes ✅ (le plus courant)
- **85.59B** — Autres enseignements
- **85.32Z** — Enseignement technique/professionnel

Régime social : **CIPAV** ou **SSI** selon date d'inscription.
Régime fiscal : **micro-BNC** (abattement 34%).
Seuil micro libéral 2026 : **77 700€** de CA/an.

---

## 💰 Modèle économique typique

```
Prix journée formation OPCO facturée à la PME : 1 200 € HT
   ├─ Ton OF garde : 400-600 € (margin + Qualiopi + commercial)
   └─ Formateur AE facture : 600-800 € HT
       Sur lesquels il paye :
       ├─ Cotisations URSSAF micro : ~22% (libéral)
       └─ Impôt revenu : selon TMI
```

---

## 📄 Documents à générer pour chaque formateur

1. **Contrat de prestation de services** (clauses anti-requalification)
2. **Convention de sous-traitance pédagogique** (OF → formateur AE)
3. **Annexe Qualiopi** : critères qualité, évaluation
4. **Mandat de facturation** (optionnel)
5. **RIB + RC Pro** (assurance ~80-150€/an obligatoire)
