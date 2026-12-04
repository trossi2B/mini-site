# Décisions

Journal des choix du projet, du plus ancien au plus récent. Chaque entrée : date, décision, raison.

## 2026-12-04 — Fondations

- **HTML et CSS seulement, sans JavaScript.** Raison : le plus simple possible, rien à installer pour le site.
- **3 pages : Accueil, Produits, Contact / infos pratiques.** Raison : assez pour avoir de vrais liens entre pages à tester, sans dépasser la limite de 3.
- **Activité fictive : une boulangerie de quartier.** Tous les textes, prix et coordonnées sont inventés.
- **Pas de mise en ligne (pas de GitHub Pages).** Le site s'ouvre en local.
- **Aucun lien externe dans le site.** Raison : le test des liens peut tourner hors ligne et ne dépend d'aucun site tiers.
- **Test des liens : lychee via GitHub Actions, en mode hors ligne (liens internes seulement).** L'action est épinglée par l'empreinte complète (SHA) de son commit, et le workflow n'a que le droit de lecture (`contents: read`). Raison : rien à installer localement, résultat reproductible, et une version d'action ne peut pas être remplacée à notre insu. Mis en place à l'étape 2.
- **Coordonnées fictives** : e-mail sur le domaine réservé `example.com`, numéro de téléphone pris dans la plage que l'ARCEP réserve aux œuvres de fiction (plage exacte à vérifier à l'étape 5). Raison : ne jamais tomber sur une vraie personne.
- **Commits signés du nom `trossi2B` et de l'adresse noreply GitHub du compte** (réglés pour ce dépôt seulement, sans `--global`). Raison : le dépôt est public ; ni le vrai nom ni une adresse e-mail personnelle ne doivent apparaître dans l'historique. Le nom du compte GitHub est déjà public, il n'apprend rien de plus.
- **`.claude/settings.json` interdit à Claude** de lire `~/Secrets/**`, `.env` et `.env.*`, et d'utiliser tout outil MCP (`mcp__*`). Raison : le dépôt est public ; Claude n'a besoin ni de secrets ni de services externes pour ce projet.

## 2026-12-04 — Test des liens

- **Workflow `.github/workflows/liens.yml`, lancé sur chaque PR vers `main`, contrôle nommé `liens`.** Raison : un nom court et stable à déclarer comme « status check » obligatoire dans la protection de `main`.
- **lychee-action v2.9.0 (lychee v0.24.2) et actions/checkout v7.0.1, tous deux épinglés par l'empreinte complète de leur commit.** Raison : même protection pour l'action de récupération du code que pour lychee.
- **lychee avec `--offline` et `--include-fragments`.** Raison : liens internes seulement, sans accès à Internet ; les ancres (`#section`) sont aussi vérifiées (critère 4 de la spécification).
- **`persist-credentials: false` sur la récupération du code.** Raison : le jeton GitHub n'est pas conservé sur la machine de test, qui n'en a pas besoin.
- **Dans une séance Claude Code dans le cloud, l'identité git (`trossi2B` + adresse noreply du compte) est réglée pour ce dépôt seulement avant le premier commit.** Raison : l'environnement cloud utilise par défaut une identité « Claude », contraire à la règle 4.
