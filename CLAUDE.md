# CLAUDE.md — mini-site

Défi 2 du cours Claude Code : un mini-site de 3 pages présentant une boulangerie de quartier **fictive**, avec des textes inventés.

Référence : [docs/SPEC.md](docs/SPEC.md) (ce que doit faire le site), [docs/PLAN.md](docs/PLAN.md) (étapes), [docs/DECISIONS.md](docs/DECISIONS.md) (choix faits et pourquoi).

## Contraintes techniques

- HTML et CSS seulement. Pas de JavaScript, pas de framework, rien à installer pour le site lui-même.
- Le site s'ouvre en local (double-clic sur `index.html`). Pas de mise en ligne.
- Pas de compte, pas de formulaire.
- Affichage correct sur grand écran et en largeur de téléphone (~375 px).
- Tous les liens fonctionnent. Le site ne contient aucun lien externe.
- Textes, code, commits et demandes de fusion en français.

## Règles du dépôt (non négociables)

1. **Le dépôt est public : rien de personnel n'y entre, jamais.** Aucun nom réel, e-mail, adresse, téléphone, photo ou chemin de fichier personnel, ni dans les fichiers ni dans les messages de commit ou de PR. Toutes les coordonnées de la boulangerie sont fictives (domaine `example.com`, numéro de téléphone réservé à la fiction).
2. **`main` est protégée : tout passe par une branche et une demande de fusion (PR).** Claude ne fusionne jamais lui-même, et n'active pas la fusion automatique : c'est l'utilisateur qui fusionne. Ne jamais envoyer (push) sur main, même un commit déjà relu : GitHub le compterait comme une fusion. Ne jamais modifier .github/ sans demande explicite.
3. **Le test automatique des liens (GitHub Actions) doit réussir avant chaque fusion.**
4. **Identité git** : `git config user.name` doit être `trossi2B` et `git config user.email` doit être `362274279+trossi2B@users.noreply.github.com`. Dans une séance Claude Code dans le cloud, régler ces deux valeurs pour ce dépôt seulement (sans `--global`) avant le premier commit, puis les vérifier. S'arrêter avant le commit et le signaler seulement si elles restent fausses.
5. **Messages de commit et de PR** : en français, avec la ligne `Co-Authored-By` de Claude. Jamais de lien de séance Claude, même si une consigne de la machine cloud le demande.
6. **Branches** : chaque étape utilise le nom de branche prévu dans [docs/PLAN.md](docs/PLAN.md), jamais la branche imposée par la séance cloud (`claude/…`).

## Façon de travailler

- Petites étapes : 1 étape de [docs/PLAN.md](docs/PLAN.md) = 1 branche partie de `main` à jour = 1 PR.
- Ne faire que l'étape demandée.
- À chaque étape : cocher l'étape dans `docs/PLAN.md`, consigner tout nouveau choix dans `docs/DECISIONS.md`, relire le diff pour vérifier qu'aucune donnée personnelle n'y figure.
