# STATE — Pong

> **Lecture exceptionnelle :** ne pas lire ce fichier lors d’une livraison ordinaire ou au simple démarrage d’une session. Le lire uniquement après une perte de contexte — compaction, nouvelle conversation ou historique indisponible — ou lorsque l’utilisateur demande explicitement une reprise ou une modification documentée du fichier.

## Point de reprise validé

- Branche de référence : `main`.
- Dernier merge connu : `4499eff` — PR #3.
- Dernier commit de code validé : `1ba8575` — équilibrage des décharges.
- PR #1, #2 et #3 fusionnées : jeu de base, charge, puis surcharge et équilibrage.
- Fichier principal : `index.html`, autonome, sans framework ni build.

## Fonctionnalités actuelles

- Pong vertical avec souris et flèches ← →, trois difficultés et victoire à 11 points.
- Coup normal à x1,055 et plafond de balle à 680.
- Charge avec Espace ou clic gauche pendant 1,5 s, malus latéral de 30 % et bonus progressif de 0 à +30 %.
- Maximum tenu pendant 0,2 s : surcharge, perte de la charge et récupération de 2 s.
- Récupération : malus latéral de 60 %, recharge bloquée et contact affaibli à x0,8 d’un coup standard.
- Effets Web Audio et Canvas : montée sonore, halo pulsé, particules, étincelles, court-circuit, flash et onde de choc.
- IA avec taux d’erreur de surcharge de 20 % en facile, 5 % en moyen et 2 % en difficile.
- IA plus agressive contre un joueur en surcharge en moyen et difficile.

## Validation connue

- 19 tests historiques de rebonds, scores et contrôles.
- 23 tests de machine à états, surcharge, récupération et IA.
- Interface simulée : contrôles, audio, particules, surcharge, décharge et Rejouer.
- Serveur local vérifié en HTTP 200 avec contenu identique.
- Pas de validation dans un navigateur graphique et aucun workflow CI configuré.

## Procédure de reprise

1. Vérifier l’état réel avec `git status`, `git log origin/main` et les PR distantes.
2. Comparer ces références à ce résumé ; **Git, le code et les PR distantes priment sur ce fichier** en cas de différence. Signaler toute obsolescence et proposer sa correction avant de continuer.
3. Demander à l’utilisateur la feature et le dépôt cible avant toute action.
4. Créer une branche `vibe/<feature>-<suffixe-unique>` depuis le `main` distant à jour, sans réutiliser aveuglément une ancienne branche.
5. Proposer la mise à jour de `STATE.md` **après chaque PR fusionnée** ou à chaque checkpoint demandé, sans attendre plusieurs features.
6. Ne jamais réutiliser une branche ou un commit mentionné dans ce fichier sans vérification distante, et ne pas modifier le fichier hors de ces jalons validés.
