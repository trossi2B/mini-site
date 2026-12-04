# Plan — étapes

Règle : 1 étape = 1 branche partie de `main` à jour = 1 PR. Claude pousse la branche et ouvre la PR ; seul l'utilisateur fusionne. Chaque étape coche sa case ici et consigne ses choix dans [DECISIONS.md](DECISIONS.md).

Avant chaque commit : si `git config user.name` n'est pas `trossi2B`, ou si `git config user.email` n'est pas l'adresse noreply GitHub du compte, s'arrêter avant le commit et le signaler.

- [x] **1. Fondations** (branche `fondations`) — `CLAUDE.md`, `docs/SPEC.md`, `docs/PLAN.md`, `docs/DECISIONS.md`, `.gitignore`, `.claude/settings.json`. Aucune page.
  - Seule PR fusionnée avant l'existence du test des liens.
- [x] **2. Test des liens** (branche `ci-liens`) — `.github/workflows/liens.yml`, lancé sur chaque PR vers `main`.
  - lychee sur les fichiers `.html` et `.md` du dépôt, **liens internes seulement, sans accès à Internet** (option hors ligne de lychee, à vérifier dans sa documentation). Le site n'a aucun lien externe.
  - Action lychee **épinglée par l'empreinte complète (SHA) de son commit**, pas par un numéro de version.
  - Droits du workflow limités à la lecture : `permissions: contents: read`.
  - Ensuite, l'utilisateur ajoute ce test comme « status check » obligatoire dans la protection de `main` (Claude lui indique le nom exact du check après son premier passage).
- [ ] **3. Squelette + Accueil** (branche `page-accueil`) — `index.html` + `style.css` : en-tête et navigation, pied de page, balise `viewport`, CSS « mobile d'abord » avec une règle `@media` pour les grands écrans. Les liens vers les pages pas encore créées ne sont ajoutés qu'à leur étape.
- [ ] **4. Page Produits** (branche `page-produits`) — `produits.html` : pains, viennoiseries, pâtisseries, prix inventés ; lien ajouté dans la navigation.
- [ ] **5. Page Contact / infos pratiques** (branche `page-contact`) — `contact.html` : horaires, adresse et téléphone fictifs, accès en texte ; aucun formulaire.
- [ ] **6. Vérification d'affichage** (branche `finitions`) — contrôle à 375 px et en grand écran, corrections CSS, textes alternatifs, contraste.
- [ ] **7. Bilan** (branche `bilan`) — `README.md` (comment ouvrir le site en local), ce plan entièrement coché, `DECISIONS.md` à jour.
