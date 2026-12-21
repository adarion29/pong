# STATE — Pong

> **Lecture exceptionnelle :** ne pas lire ce fichier lors d’une livraison ordinaire ou au simple démarrage d’une session. Le lire uniquement après une perte de contexte — compaction, nouvelle conversation ou historique indisponible — ou lorsque l’utilisateur demande explicitement une reprise ou une modification documentée du fichier.

## Point de reprise validé

- Branche de référence : `main`.
- Dernier merge connu : `67e32a5` — PR #5.
- Dernier commit de code validé : `eb36cd2` — contrôles du joueur 2 compatibles AZERTY/QWERTY.
- PR #1 à #5 fusionnées : jeu de base, charge, surcharge et équilibrage, maintenance de ce fichier, puis mode 2 joueurs local et correctif AZERTY.
- Fichier principal : `index.html`, autonome, sans framework ni build.
- Ce checkpoint ne change pas le code du jeu ; il met seulement à jour les références et les validations connues.

## Fonctionnalités actuelles

- Pong vertical, solo contre IA ou 2 joueurs local, trois difficultés en solo et victoire à 11 points.
- Coup normal à x1,055 et plafond de balle à 680.
- Charge pendant 1,5 s, malus latéral de 30 % et bonus progressif de 0 à +30 % selon le niveau au contact.
- Maximum tenu pendant 0,2 s : surcharge, perte de la charge et récupération de 2 s.
- Récupération : malus latéral de 60 %, recharge bloquée et contact affaibli à x0,8 d’un coup standard.
- Effets Web Audio et Canvas : montée sonore, halo pulsé, particules, étincelles, court-circuit, flash et onde de choc.
- IA avec taux d’erreur de surcharge de 20 % en facile, 5 % en moyen et 2 % en difficile.
- IA plus agressive contre un joueur en surcharge en moyen et difficile.
- Mode local sans IA : joueur 1 avec flèches ← → et Entrée ; joueur 2 avec Q/D et E, détectés par `event.key` normalisé pour rester utilisables sur AZERTY et QWERTY.
- Charges et surcharges simultanées sans interférence, rebonds symétriques, jauge du haut inversée et écrans « Joueur 1 gagne » / « Joueur 2 gagne » avec Rejouer et Retour au menu.
- Option tactile split-screen multi-pointeurs : moitiés haute et basse, glisser pour déplacer et zone centrale CHARGE pour maintenir la charge.

## Validation connue

- Avant expiration du sandbox : 54 tests logiques réussis — 19 historiques, 23 sur la surcharge et 12 sur le mode local — plus les interfaces solo et 2 joueurs.
- Après expiration du sandbox : `/tmp/test-azerty.cjs` recréé, avec 8 tests AZERTY/QWERTY/solo réussis, dont `key: "q"` associé à `code: "KeyA"`, les majuscules, les doubles charges et l’IA solo.
- Serveur local revérifié en HTTP 200 après le correctif AZERTY.
- Les anciens scripts de test de `/tmp` ont été perdus lors de l’expiration du sandbox ; seul le test AZERTY a été recréé.
- Pas de validation dans un navigateur graphique et aucun workflow CI configuré.

## Procédure de reprise

1. Vérifier l’état réel avec `git status`, `git log origin/main` et les PR distantes.
2. Comparer ces références à ce résumé ; **Git, le code et les PR distantes priment sur ce fichier** en cas de différence. Signaler toute obsolescence et proposer sa correction avant de continuer.
3. Demander à l’utilisateur la feature et le dépôt cible avant toute action.
4. Créer une branche `vibe/<feature>-<suffixe-unique>` depuis le `main` distant à jour, sans réutiliser aveuglément une ancienne branche.
5. Proposer la mise à jour de `STATE.md` **après chaque PR fusionnée** ou à chaque checkpoint demandé, sans attendre plusieurs features.
6. Ne jamais réutiliser une branche ou un commit mentionné dans ce fichier sans vérification distante, et ne pas modifier le fichier hors de ces jalons validés.
