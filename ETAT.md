# État
## v0.1.0 (23/11/2026)
- Première version : détection des critiques/maladresses dans les cartes CoC7 (totaux `dice-total critical|fumble`), bouton Gardien sur la carte, tirage dans des RollTables du monde, carte de conséquence thémée, bouton « Retirer », réglages `auto` et `visibilite`.
- 12 familles × 2 tables × 8 résultats, textes dans `scripts/data.js`, créées au premier lancement (Gardien actif) dans le dossier « Critiques et maladresses ».
- Association compétence → famille : nom de l'objet compétence retrouvé via `flags.CoC7.load` si possible, sinon intitulé du jet (flavor), puis expressions régulières sur le nom sans accents.
- **Testé et approuvé par Stéphane en jeu (25/11/2026).** (Ancienne note : non testé, points incertains levés.) Points incertains : clés exactes de `flags.CoC7.load` (skillId…), format des résultats de RollTable en v14 (`name`), hook `renderChatMessageHTML` sur les cartes CoC7, affichage du bouton si la carte est re-rendue.
- À faire : version moderne des textes (2026) à part, import/export des tables, test avec un vrai 01 et une vraie maladresse.
- Fenêtre d'essai sans jet : bouton dans les réglages du module (menu), `api.tester()` pour une macro, `api.tester(cle, kind)` pour tirer directement ; déclenche aussi l'effet de Critiques du Mythe s'il est actif.

- Bannière 1280×320 (`.github/banner.png`) en tête du README, dépôt public créé par Stéphane le 25/11/2026, code poussé sur `main`.

## v0.2.0 (03/12/2026)
- **Qui voit la conséquence** (demande de Stéphane : toute la table voyait le résultat) : nouveau choix « Le Gardien et le joueur concerné », **par défaut**. La carte est chuchotée aux Gardiens et aux joueurs propriétaires de l'investigateur qui a fait le jet (et à l'auteur du jet s'il est joueur). Autres choix : « Le Gardien seulement », « Tout le monde ». Le bouton « Retirer » garde les mêmes destinataires.
- **Macro « Tables de critiques (Gardien) »** créée une fois au lancement dans le dossier de macros « Outils de la table », visible du Gardien seul : elle ouvre la fenêtre de tirage sans jet, qui propose maintenant l'**investigateur concerné**. Icône dorée de `coc7-macros-perso` (copie dans `assets/macro-tables-critiques.svg`). Réglage monde `macroCreee`.
- Un monde où le réglage avait été enregistré sur « Tout le monde » le garde : le changer dans les réglages du module.
- `api.tester(cle, kind, acteurId)` : troisième paramètre facultatif, l'investigateur concerné.
- Test FoundyTest `s-critiques-visibilite.mjs` (Gardien puis joueur) : tout OK.


## v0.2.1 (03/12/2026)
- Le zip de la release contient maintenant le dossier `assets` (icône de secours de la macro, utilisée quand coc7-macros-perso n'est pas actif). Rien d'autre ne change.
