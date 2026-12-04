# Spécification — mini-site de la boulangerie fictive

## Objet

Un site vitrine de 3 pages pour une boulangerie de quartier **inventée**. Tous les textes, noms, prix, horaires et coordonnées sont fictifs.

## Pages

| Page | Fichier | Contenu prévu |
|---|---|---|
| Accueil | `index.html` | Présentation de la boulangerie, son histoire (inventée), ce qui la distingue, liens vers les deux autres pages. |
| Produits | `produits.html` | Pains, viennoiseries, pâtisseries, avec des prix inventés. |
| Contact / infos pratiques | `contact.html` | Horaires, adresse et téléphone fictifs, accès décrit en texte. Aucun formulaire. |

Toutes les pages partagent le même en-tête (nom de la boulangerie et navigation vers les 3 pages), le même pied de page et une seule feuille de style `style.css`.

## Ce que le site ne fait pas

- Pas de compte, pas de connexion, pas de formulaire.
- Pas de JavaScript, pas de framework, rien à installer.
- Pas de lien externe.
- Pas de mise en ligne : le site s'ouvre en local.
- Aucune donnée personnelle réelle.

## Critères d'acceptation

1. Les 3 pages s'ouvrent en local, depuis `index.html`, et la navigation permet d'aller de n'importe quelle page vers les deux autres.
2. À une largeur de 375 px, aucune page ne provoque de défilement horizontal et les textes restent lisibles sans zoom.
3. À une largeur de 1280 px ou plus, la mise en page reste lisible (largeur de texte limitée, pas de lignes interminables).
4. Tous les liens internes pointent vers une page ou une ancre existante.
5. Le test automatique des liens (GitHub Actions) est vert sur la PR avant fusion.
6. Aucune donnée personnelle dans les fichiers ni dans l'historique git.
