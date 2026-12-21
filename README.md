# Pong

Jeu Pong rétro jouable dans le navigateur, réalisé en HTML, CSS et JavaScript vanilla.

## Modes de jeu

### 1 joueur (contre IA)

- Raquette du bas : souris ou flèches ← →.
- Charge : maintenir Espace ou le clic gauche.
- Choix de la difficulté : facile, moyen ou difficile.

### 2 joueurs (local)

- **Joueur 1, raquette du bas :** flèches ← → pour se déplacer et **Entrée** pour charger.
- **Joueur 2, raquette du haut :** **Q / D** pour se déplacer et **E** pour charger.
- **Choix documenté :** E est retenu parce qu’il est proche de Q / D et utilisable d’une main. Espace reste réservé au mode solo. Les lettres Q / D / E sont détectées avec `event.key`, donc selon le caractère tapé et non la position QWERTY : le mapping fonctionne sur **AZERTY comme sur QWERTY**.
- Les deux jauges sont visibles ; celle du haut se remplit de droite à gauche.
- Le sélecteur de difficulté est masqué : aucune IA ne contrôle une raquette dans ce mode.

### Option tactile split-screen

Sur un appareil détecté comme tactile, le mode 2 joueurs propose une option split-screen :

- moitié haute pour le joueur 2, moitié basse pour le joueur 1 ;
- toucher-glisser dans sa moitié pour déplacer sa raquette ;
- maintenir le doigt dans la zone centrale **CHARGE** pour charger ;
- les pointeurs des deux joueurs sont indépendants et peuvent être utilisés simultanément.

Dans tous les modes, déchargez avant la fin des 0,2 s de grâce au maximum pour éviter la surcharge.

## Lancer le jeu

Ouvrez `index.html` dans un navigateur ou lancez un serveur local :

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Puis ouvrez [le jeu dans votre navigateur](http://127.0.0.1:8000).
