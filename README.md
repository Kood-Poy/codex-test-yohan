# Agence de chasse de têtes automatisée (24/7)

Ce dépôt décrit une architecture et un plan d’implémentation pour automatiser un processus de recrutement à grande échelle à partir de 25 000 CVs, 1 000 fiches d’entrevue, un flux d’offres (XML) et une stack n8n + Supabase + GPT.

## 🎯 Objectif métier

- **Réactivité immédiate** : détection des nouvelles offres toutes les 15 minutes.
- **Exploitation du “gisement” documentaire** : CVs et entretiens redeviennent actionnables via recherche sémantique.
- **Automatisation des tâches répétitives** : extraction, normalisation, matching, scoring et notifications.

---

## 🧠 Vue d’ensemble de la stack

- **Cerveau IA** : OpenAI (GPT-4o) ou Claude Desktop via n8n-MCP.
- **Orchestration** : n8n 2.6.3 (Railway hobby 5$/mois).
- **Mémoire** : Supabase (PostgreSQL + pgvector).
- **Stockage fichiers** : Google Drive.
- **Déclencheur externe** : Flux XML (site web source d’offres).

---

## 🧩 Architecture logique

```
[Flux XML] ──▶ [n8n Ingestion] ──▶ [Supabase - jobs]
                                 └─▶ [Matching + Scoring]
[Google Drive] ─▶ [n8n Parse CV/Entrevues] ─▶ [Supabase - profiles]
```

### 1) Ingestion des offres (quotidienne ou manuelle)
- Cron (24h) **ou** déclenchement manuel → Téléchargement flux XML.
- Parsing → Normalisation (titre, localisation, skills, seniorité…).
- Enregistrement dans `jobs` + vectorisation.

### 2) Ingestion des CVs / fiches d’entrevue (incrémentale)
- Sync Google Drive (création/modification) **uniquement**.
- OCR si nécessaire + extraction (n8n nodes + GPT).
- Normalisation (skills, expériences, langues, certifications…).
- Enregistrement dans `profiles` + vectorisation **seulement pour les documents nouveaux/modifiés**.

### 3) Matching & scoring
- Embeddings jobs ↔ profiles (pgvector).
- Score hybride :
  - Similarité sémantique
  - Hard filters (localisation, disponibilité, langue)
  - Poids custom (priorités business)

### 4) Notifications & tri
- Classement par score + seuil de qualité.
- Alertes instantanées (email/Slack/CRM).

---

## 🗃️ Schéma de données suggéré (Supabase)

### `profiles`
| Colonne | Type | Description |
|---|---|---|
| id | uuid | Identifiant candidat |
| full_name | text | Nom complet |
| raw_text | text | Texte brut CV / entretien |
| skills | text[] | Skills normalisés |
| seniority | text | junior / mid / senior |
| location | text | Ville / pays |
| embedding | vector | Embedding texte |

### `jobs`
| Colonne | Type | Description |
|---|---|---|
| id | uuid | Identifiant job |
| title | text | Titre poste |
| description | text | Description brute |
| requirements | text[] | Skills / exigences |
| location | text | Localisation |
| embedding | vector | Embedding texte |

### `matches`
| Colonne | Type | Description |
|---|---|---|
| id | uuid | Identifiant match |
| job_id | uuid | Référence job |
| profile_id | uuid | Référence candidat |
| score | numeric | Score final |
| score_breakdown | jsonb | Détails scoring |
| status | text | new / reviewed / contacted |

---

## 🔁 Workflow n8n (résumé)

1. **CRON 24h ou manuel** → fetch XML → parse → insert job + embedding.
2. **Drive Trigger (incrémental)** → extract CV → normalize → insert profile + embedding.
3. **Match** : pour chaque nouveau job, recherche top 50 profiles par similarité.
4. **Scoring** : filtrage + re-score + insertion dans `matches`.
5. **Notification** : envoi des meilleurs matches.

---

## ✅ Prochaines étapes

- Définir un format standard d’extraction (skills, rôles, années d’expérience).
- Configurer la gouvernance des embeddings (modèle, dimension, coût).
- Déployer un dashboard de suivi (qualité des matches, taux de contact).

---

## 📌 Bonus – KPI recommandés

- Temps moyen de réponse à une nouvelle offre.
- Taux de matching > seuil.
- Taux de conversion entretien / shortlist.
- Coût par shortlist (infra + API).

---

Si tu veux, je peux fournir :
- les workflows n8n exportés,
- scripts SQL de création de tables,
- prompts d’extraction CV optimisés,
- stratégie de versioning / qualité de données.
