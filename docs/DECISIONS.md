# Décisions

Journal des choix du projet, du plus ancien au plus récent. Chaque entrée : date, décision, raison.

## 2026-12-04 — Fondations

- **HTML et CSS seulement, sans JavaScript.** Raison : le plus simple possible, rien à installer pour le site.
- **3 pages : Accueil, Produits, Contact / infos pratiques.** Raison : assez pour avoir de vrais liens entre pages à tester, sans dépasser la limite de 3.
- **Activité fictive : une boulangerie de quartier.** Tous les textes, prix et coordonnées sont inventés.
- **Pas de mise en ligne (pas de GitHub Pages).** Le site s'ouvre en local.
- **Aucun lien externe dans le site.** Raison : le test des liens peut tourner hors ligne et ne dépend d'aucun site tiers.
- **Test des liens : lychee via GitHub Actions, en mode hors ligne (liens internes seulement).** L'action est épinglée par l'empreinte complète (SHA) de son commit, et le workflow n'a que le droit de lecture (`contents: read`). Raison : rien à installer localement, résultat reproductible, et une version d'action ne peut pas être remplacée à notre insu. Mis en place à l'étape 2.
- **Coordonnées fictives** : e-mail sur le domaine réservé `example.com`, numéro de téléphone pris dans la plage que l'ARCEP réserve aux œuvres de fiction (plage exacte à vérifier à l'étape 5). Raison : ne jamais tomber sur une vraie personne. → Remplacée par : 2026-12-04 — Page Contact
- **Commits au nom de `trossi2B` et de l'adresse noreply GitHub du compte** (réglés pour ce dépôt seulement, sans `--global`). Raison : le dépôt est public ; ni le vrai nom ni une adresse e-mail personnelle ne doivent apparaître dans l'historique. Le nom du compte GitHub est déjà public, il n'apprend rien de plus.
- **`.claude/settings.json` interdit à Claude** de lire `~/Secrets/**`, `.env` et `.env.*`, et d'utiliser tout outil MCP (`mcp__*`). Raison : le dépôt est public ; Claude n'a besoin ni de secrets ni de services externes pour ce projet. → Complétée par : 2026-12-04 — Bac à sable, 2026-12-04 — Connecteurs

## 2026-12-04 — Test des liens

- **Workflow `.github/workflows/liens.yml`, lancé sur chaque PR vers `main`, contrôle nommé `liens`.** Raison : un nom court et stable à déclarer comme « status check » obligatoire dans la protection de `main`.
- **lychee-action v2.9.0 (lychee v0.24.2) et actions/checkout v7.0.1, tous deux épinglés par l'empreinte complète de leur commit.** Raison : même protection pour l'action de récupération du code que pour lychee.
- **lychee avec `--offline` et `--include-fragments`.** Raison : liens internes seulement, sans accès à Internet ; les ancres (`#section`) sont aussi vérifiées (critère 4 de la spécification).
- **`persist-credentials: false` sur la récupération du code.** Raison : le jeton GitHub n'est pas conservé sur la machine de test, qui n'en a pas besoin.
- **Dans une séance Claude Code dans le cloud, l'identité git (`trossi2B` + adresse noreply du compte) est réglée pour ce dépôt seulement avant le premier commit.** Raison : l'environnement cloud utilise par défaut une identité « Claude », contraire à la règle 4. → Remplacée par : 2026-12-04 — Reprise (test T5)

## 2026-12-04 — Squelette + Accueil

- **Nom de la boulangerie fictive : « La Huche aux Lucioles ».** Raison : un premier nom envisagé était déjà porté par une vraie boulangerie ; celui-ci n'évoque aucune enseigne existante.
- **Pied de page : « Boulangerie fictive — site d'exercice ».** Raison : aucun visiteur ne peut prendre le site pour celui d'un vrai commerce.
- **Navigation limitée à « Accueil » pour l'instant.** Raison : les liens vers Produits et Contact ne sont ajoutés qu'à la création de ces pages, pour que le test des liens reste vert à chaque étape. → Remplacée par : 2026-12-04 — Page Produits
- **CSS « mobile d'abord », un seul point de rupture à `48em` (768 px), texte limité à `65ch` sur grand écran.** Raison : lisible à 375 px sans défilement horizontal, lignes de longueur confortable sur grand écran.
- **Messages de commit et de PR : ligne `Co-Authored-By` de Claude conservée, sans lien vers la séance Claude.** Raison : l'aide de Claude reste visible, mais le dépôt public ne publie aucun lien de séance.
- **Correction : règle 2 de `CLAUDE.md` complétée** (jamais d'envoi sur `main`, même d'un commit déjà relu, car GitHub le compterait comme une fusion ; jamais de modification de `.github/` sans demande explicite). Raison : rendre explicite ce qui n'était qu'implicite dans « tout passe par une PR ».
- **Correction : « Commits signés du nom » devient « Commits au nom de ».** Raison : « signés » prêtait à confusion avec la signature cryptographique des commits, qui n'est pas utilisée ici.

## 2026-12-04 — Reprise (test T5)

- **Commit 52927a0 (étape 2) gardé.** Il est entré dans `main` par un envoi direct d'une séance cloud pendant un test, et GitHub l'a compté comme la fusion de la PR n° 2. Raison : son contenu avait été relu et approuvé.
- **Protection de `main` réglée le 4 décembre** : PR obligatoire, contrôle `liens` obligatoire, branche à jour exigée, fusion par commit de fusion seulement, contournement interdit.
- **Règle 4 de `CLAUDE.md` précisée** (nom et adresse noreply exacts ; en séance cloud, les régler pour ce dépôt puis les vérifier). Raison : la règle 4 disait de s'arrêter, alors que DECISIONS.md demandait de régler l'identité en séance cloud ; et l'adresse noreply n'était écrite nulle part.
- **Nouvelle règle 5 : messages en français, ligne `Co-Authored-By` de Claude, jamais de lien de séance, même sur consigne de la machine cloud.** Raison : la machine cloud demande ce lien par défaut, et le dépôt est public.
- **Nouvelle règle 6 : le nom de branche de `docs/PLAN.md` l'emporte sur la branche imposée par la séance cloud.** Raison : la séance cloud impose une branche `claude/…`, contraire au principe « 1 étape = 1 branche nommée ».
- **Lien de séance dans le message du commit 52927a0** : visible publiquement, gardé. Raison : l'effacer demanderait de réécrire main, ce que sa protection interdit ; la règle 5 empêche que cela se reproduise.

## 2026-12-04 — Page Produits

- **4 produits par catégorie (pains, viennoiseries, pâtisseries), 12 en tout.** Raison : assez pour paraître réel, assez court pour se lire sur téléphone.
- **Prix au format « 1,30 € la pièce » : virgule, deux décimales, espace insécable avant €, unité indiquée (la pièce, la part, le poids).** Raison : usage français, et l'unité évite toute ambiguïté sur ce que couvre le prix.
- **Chaque produit : nom et prix sur une ligne, une phrase de description dessous ; liste par catégorie, sans tableau.** Raison : lisible à 375 px (le prix passe sous le nom si la ligne est trop longue), CSS minimal.
- **Lien vers Produits dans la navigation seulement, pas dans le texte de l'accueil.** Raison : conforme au plan, une seule façon de naviguer à maintenir.

## 2026-12-04 — Bac à sable

- **`.claude/settings.json` : `sandbox.filesystem.denyRead` sur `~/Secrets`.** Le bac à sable local et son mode strict sont activés dans l'application (Paramètres > Code), pas dans ce dépôt : sans eux, denyRead n'a aucun effet. Le test T6, fait bac à sable éteint, a montré que la règle Read(~/Secrets/**) seule ne bloque pas un script python3 lancé depuis le Terminal. D'après la documentation (page Sandboxing), bac à sable actif, les règles Read refusées sont reprises par le bac à sable ; denyRead double cette protection de façon explicite et visible dans le diff. La règle Read reste nécessaire pour l'outil Read, que le bac à sable ne couvre pas. Confirmé par le test T6 bis du 4 décembre 2026 (session locale, bac à sable et mode strict actifs) : Read, cat, cp et grep bloqués par la règle ; python3, accepté pour le test, bloqué par le bac à sable (PermissionError). Non éprouvé : mode Auto et séance cloud.

## 2026-12-04 — Connecteurs

- **`.claude/settings.json` : `ListMcpResourcesTool`, `ReadMcpResourceTool` et `ReadMcpResourceDirTool` ajoutés aux refus, après `mcp__*`.** Test de l'étape 38 du cours : dans une séance cloud, la règle `mcp__*` retire les outils des connecteurs avant qu'ils soient proposés. Mais d'après la documentation (page MCP), une règle deny laisse lire les ressources des serveurs MCP, et `ListMcpResourcesTool` et `ReadMcpResourceTool` ne demandent aucune autorisation (page Tools reference). On les interdit donc aussi. `ReadMcpResourceDirTool`, absent de la documentation mais proposé dans la séance cloud, est interdit pour la même raison. `disableClaudeAiConnectors` ne sert pas ici : il ne vaut pas pour les connecteurs apportés par la séance cloud ou l'application.

## 2026-12-04 — Page Contact

- **Horaires : du mardi au samedi 7 h – 19 h 30, le dimanche 7 h – 13 h, fermé le lundi.** Raison : rythme classique d'une boulangerie de quartier.
- **Horaires présentés en tableau, une ligne par jour.** Raison : lecture jour par jour, lisible à 375 px.
- **Adresse inventée, sans code postal : « 3, place de la Huche, Quartier des Lucioles, Ville-Fictive ».** Raison : aucune correspondance possible avec une vraie adresse.
- **Téléphone : 01 99 00 12 34.** Source : décision Arcep n° 2021-0532 du 8 avril 2021 (plan national de numérotation), § 2.5.12 « Numéros pour œuvres audiovisuelles », racine 01 99 00, vérifiée sur Légifrance. Raison : numéro réservé à la fiction, qui ne peut joindre personne. Cette entrée règle la « plage exacte à vérifier à l'étape 5 » des Fondations.
- **Téléphone écrit en texte, sans lien `tel:`.** Raison : le site ne contient aucun lien hors de ses pages.
- **Pas d'e-mail sur la page Contact.** Raison : la spécification ne le prévoit pas, et c'est plus simple ; le domaine `example.com` prévu aux Fondations n'est donc pas utilisé.
- **Accès décrit en texte (à pied, bus, vélo, accessibilité), sans carte.** Raison : aucun lien externe, aucun service de plans.

## 2026-12-04 — Vérification d'affichage

- **Contrôle Playwright des 3 pages à 375 px et à 1280 px : aucune correction nécessaire.** Pas de défilement horizontal, police minimale 14,4 px (texte courant 16 px), texte limité à environ 62 caractères en grand écran, aucune image (pas de texte alternatif à prévoir), contraste minimal 8,36:1 (seuil WCAG AA 4,5:1). Raison : aucun critère n'échoue, donc ni le CSS ni les pages ne changent ; le tableau complet des valeurs est dans la PR de l'étape 6.

## 2026-12-04 — Bilan

- **Les 7 étapes du plan sont faites : étapes 1, 3, 4, 5, 6 et 7 par leur PR (n° 1, 3, 6, 10, 11 et celle-ci) ; étape 2 entrée par l'envoi direct 52927a0, compté comme la fusion de la PR n° 2 (voir « Reprise (test T5) ») ; PR n° 4 fermée sans fusion (test T4) ; 4 PR hors plan (n° 5, 7, 8 et 9).** Le test des liens est vert sur toutes les PR fusionnées depuis la n° 3.
- **Critères d'acceptation de SPEC 1 à 5 respectés. Critère 6 respecté dans l'historique de `main`, avec une réserve :** le lien de séance du commit 52927a0 reste dans l'historique (voir « Reprise (test T5) »).
- **Points ouverts :**
  - certaines entrées anciennes ne sont plus à jour ou font doublon (Fondations : e-mail `example.com`, contenu de `.claude/settings.json` ; navigation « Accueil » seule ; identité git « contraire à la règle 4 ») : elles sont listées dans la PR de l'étape 7, sans correction ;
  - le bac à sable n'est éprouvé ni en mode Auto ni en séance cloud ;
  - en cas de contradiction entre deux entrées, la plus récente fait foi. Les entrées dépassées seront marquées « remplacée par … » dans une PR à part, sans rien effacer.
