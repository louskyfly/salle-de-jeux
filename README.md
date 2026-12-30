# Salle de jeux

Lanceur iPad (PWA) qui réunit mes jeux publiés sur `louskyfly.github.io` :
Trafic, Vol libre, Base spatiale, Le Dernier Bunker, Défense robots, City Builder, Détective et Métro Rush (onglet Solo), plus un onglet Multijoueurs : mini-jeux manette (téléphone = manette, iPad = écran), Loup-Garou et Blindtest de la classe 209.

**Jouer :** https://louskyfly.github.io/salle-de-jeux/

- Chaque jeu s'ouvre en plein écran dans une iframe de la même origine : les sauvegardes et records (localStorage) sont partagés, et les jeux sont toujours à jour.
- **Trafic** : gestion urbaine vue du dessus. La ville grandit autour de vos routes ; ponts, viaducs, fermes, entrepôts, camions de livraison, services, budget et missions jusqu'à la métropole.
- **Le Dernier Bunker** : survie/gestion en pixel art, contrats quotidiens, équipe de survivants, six salles, nuits modifiées et garde perpétuelle.
- Bouton ☰ semi-transparent (déplaçable, position mémorisée par jeu) : continuer, revenir à l'accueil ou relancer le jeu.
- Sur iPad : Safari › Partager › **Sur l'écran d'accueil** pour l'avoir en plein écran comme une appli.

Ajouter un jeu : une entrée dans le tableau `GAMES` de `index.html` (+ une image dans `img/`).

- **Multijoueurs** : les mini-jeux manette sont dans `manette/` (7 jeux). Loup-Garou et Blindtest s'ouvrent via le hub privé de lou : le lien est collé une fois sur son iPad et stocké uniquement sur l'appareil, jamais dans ce dépôt.
