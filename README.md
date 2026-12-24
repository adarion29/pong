# Pong

Jeu Pong rétro jouable dans le navigateur, réalisé en HTML, CSS et JavaScript vanilla.

## Orientation

- L’accueil propose **Portrait** ou **Paysage**, avec un aperçu schématique de chaque disposition.
- Le choix est enregistré dans `localStorage` sous la clé `pong.orientation` et rechargé à l’ouverture suivante.
- **Portrait :** terrain vertical, joueur 1 en bas et adversaire ou joueur 2 en haut.
- **Paysage :** terrain horizontal, joueur 1 à gauche et adversaire ou joueur 2 à droite ; les murs de rebond sont alors le haut et le bas.
- Pendant une partie, **R** bascule l’orientation sans réinitialiser le score, les positions relatives ni les charges en cours. Le nouveau choix est également mémorisé.

## Modes de jeu

### 1 joueur (contre IA)

- **Portrait :** raquette du bas contrôlée avec la souris ou les flèches ← →.
- **Paysage :** raquette de gauche contrôlée avec le mouvement vertical de la souris ou les flèches ↑ ↓.
- Charge : maintenir **Espace** ou le **clic gauche**.
- Choix de la difficulté : facile, moyen ou difficile.

### 2 joueurs (local)

- **Portrait, joueur 1 en bas :** flèches ← → pour se déplacer et **Entrée** pour charger.
- **Portrait, joueur 2 en haut :** **Q / D** pour se déplacer et **E** pour charger.
- **Paysage, joueur 1 à gauche :** flèches ↑ ↓ pour se déplacer et **Entrée** pour charger.
- **Paysage, joueur 2 à droite :** **Z / S** pour se déplacer verticalement et **E** pour charger.
- **Choix documenté :** Z / S sont retenus pour le déplacement vertical et E pour la charge, à proximité sur AZERTY. Espace reste réservé au mode solo. Les lettres sont détectées avec `event.key`, donc selon le caractère tapé et non la position QWERTY : les mappings Q / D / E et Z / S / E fonctionnent sur **AZERTY comme sur QWERTY**.
- Les deux jauges sont visibles. En portrait, celle du haut se remplit de droite à gauche ; en paysage, des jauges horizontales sont placées à côté des raquettes verticales.
- Le sélecteur de difficulté est masqué : aucune IA ne contrôle une raquette dans ce mode.

### Option tactile split-screen

Sur un appareil détecté comme tactile, le mode 2 joueurs propose une option split-screen :

- **Portrait :** moitié haute pour le joueur 2, moitié basse pour le joueur 1.
- **Paysage :** moitié gauche pour le joueur 1, moitié droite pour le joueur 2 ; le glisser vertical déplace les raquettes.
- Toucher-glisser dans sa moitié pour déplacer sa raquette.
- Maintenir le doigt dans la zone centrale **CHARGE** pour charger.
- Les pointeurs des deux joueurs sont indépendants et peuvent être utilisés simultanément.

Dans tous les modes et les deux orientations, les mêmes règles s’appliquent : charge proportionnelle, grâce de 0,2 s au maximum, surcharge, récupération et coup affaibli. Déchargez avant la fin de la grâce pour éviter la surcharge. Le premier à 11 points remporte la manche.

## Lancer le jeu

Ouvrez `index.html` dans un navigateur ou lancez un serveur local :

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Puis ouvrez [le jeu dans votre navigateur](http://127.0.0.1:8000).
