# Le design produit

> **Ce que ce document régit :** la méthode design quand le projet a une
> interface — principes, processus, invariants, états atteignables, grille de
> sévérité des constats, hiérarchie d'autorité des décisions design.
> **Ce qu'il ne régit pas :** la recette exhaustive et son protocole (voir
> [04_QUALITE.md](04_QUALITE.md)), ni l'inventaire des surfaces du projet —
> défini au cadrage dans
> [03_SURFACES_UX](../template/docs/cadrage/03_SURFACES_UX.md).

Un agent IA produit de l'interface plausible sans effort — c'est précisément le
danger : l'écran « qui a l'air bien » dans le code peut être cassé à l'écran
réel, ignorer la moitié des états, et résoudre un problème que l'utilisateur n'a
pas. Cette méthode donne à l'agent (et au collaborateur) le même protocole que
pour le code : **des faits, des décisions consignées, des preuves** — pas du
goût.

## 1. Les invariants gelés — définis PAR PROJET

Chaque projet gèle au cadrage, dans
[03_SURFACES_UX](../template/docs/cadrage/03_SURFACES_UX.md), ses **invariants
design : les vérités que le design ne casse JAMAIS**, quel que soit le
chantier. Exemples typiques (les valeurs sont propres au projet, le principe
est général) :

- l'autorisation est décidée côté serveur — le design n'affiche jamais une
  action comme possible quand elle ne l'est pas ([09_SECURITE.md](09_SECURITE.md)) ;
- les gates exécutables de qualité visuelle (harnais anti-débordement par
  viewport, complétude des traductions si i18n, plancher de taille de texte,
  taille minimale des cibles tactiles) **ne sont jamais affaiblis** pour faire
  passer un écran ;
- les viewports de référence du projet (mobile, tablette, desktop) sont
  nommés : tout constat et toute vérification s'y réfèrent.

Un chantier qui bute sur un invariant ne le contourne pas : il pose la question
au PO, et l'éventuelle révision est consignée
([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)).

## 2. Les dix principes

1. **Partir du job.** On conçoit pour une tâche utilisateur précise (« qui doit
   accomplir quoi, dans quel contexte »), pas pour un écran. Un écran sans job
   identifié est un écran à supprimer.
2. **Le résultat avant l'output.** Le succès se mesure au job accompli par
   l'utilisateur, pas à la quantité d'interface produite. Moins d'écrans qui
   font mieux battent plus d'écrans qui font pareil.
3. **Des preuves, pas du goût.** Un désaccord design se tranche par une
   observation vérifiable (parcours réel, mesure, friction constatée) ou par un
   arbitrage du PO consigné — jamais par « je trouve que ».
4. **Distinguer les faits des décisions.** Les faits (invariants, contraintes
   système, données réelles) ne se votent pas ; les décisions (choix de
   parcours, de hiérarchie, de style) s'arbitrent et se consignent (`D-xxx`).
   Confondre les deux produit des débats sans fin sur des faits et des choix
   silencieux sur de vraies décisions.
5. **Le code livré est une preuve, pas une référence.** L'existant établit ce
   qui EST, jamais ce qui DOIT être : copier un pattern parce qu'il est déjà là,
   c'est propager un choix que personne n'a arbitré. On s'aligne sur les
   décisions consignées, pas sur l'accident.
6. **Le plus petit changement cohérent.** Un chantier design livre le minimum
   qui résout le job entièrement — pas une refonte opportuniste des écrans
   voisins ([00_MANIFESTE.md](00_MANIFESTE.md), principe 5).
7. **Décider avant décorer.** Structure, parcours et hiérarchie de
   l'information se décident d'abord ; couleurs, espacements et styles
   viennent après. Décorer une mauvaise structure la rend juste plus chère à
   corriger.
8. **Concevoir CHAQUE état atteignable** (§4). L'écran « peuplé et heureux »
   est un état parmi huit — les sept autres sont ceux que les utilisateurs
   rencontrent les mauvais jours.
9. **Vérifier la surface RÉELLE — jamais conclure sur le visuel depuis le
   code.** Le rendu se juge rendu : navigateur réel, viewport réel, données
   réelles, rôle réel. Une capture est une preuve ; une lecture de JSX n'en est
   pas une.
10. **Un point d'entrée par tâche.** Chaque job a UN chemin évident pour
    commencer ; deux entrées concurrentes vers la même tâche = une décision non
    prise, déguisée en flexibilité.

## 3. Le processus en sept étapes

1. **Cerner le job** : qui, quoi, dans quel contexte, et le signal de succès de
   la tranche. Sans réponse, retour au cadrage.
2. **Établir les faits** : invariants gelés (§1), décisions design déjà
   consignées, données réelles (volumes, longueurs de texte réelles), état
   livré constaté sur la surface réelle.
3. **Décider la structure** : parcours, point d'entrée, hiérarchie de
   l'information, états — AVANT tout style. Les décisions nouvelles sont
   posées au PO si elles dépassent le périmètre, consignées sinon.
4. **Concevoir chaque état atteignable** (§4), sur chaque viewport de
   référence. Un état non conçu est un état conçu par accident.
5. **Construire le plus petit changement cohérent**, dans le périmètre de
   fichiers déclaré du chantier ([06_PARALLELISME.md](06_PARALLELISME.md)).
6. **Vérifier sur la surface réelle** : chaque état provoqué réellement (pas
   simulé en lisant le code), chaque viewport, chaque rôle concerné — captures
   et mesures à l'appui, versées à la PR comme preuves
   ([04_QUALITE.md](04_QUALITE.md)).
7. **Consigner** : preuves dans la PR, décisions design en `D-xxx`, constats
   hors périmètre en grille P0→P3 (§5) routés vers des chantiers à périmètres
   disjoints — la session ne corrige pas hors de son périmètre.

## 4. Chaque état atteignable

Pour chaque surface, la matrice **états × viewports** est la définition de
fini design. Les huit états canoniques :

| État | La question à laquelle l'écran répond |
|---|---|
| **Chargement** | que voit-on pendant l'attente ? (squelette, pas de saut de mise en page) |
| **Vide** | premier usage, zéro donnée : l'écran explique-t-il quoi faire ? |
| **Clairsemé** | 1-2 éléments : la mise en page tient-elle sans paraître cassée ? |
| **Peuplé** | volumes réels, textes longs réels : débordements, troncatures, pagination ? |
| **Erreur** | échec réseau/serveur : l'utilisateur sait-il quoi faire, sans perdre sa saisie ? |
| **Permission** | droits insuffisants : refus explicite, jamais un écran vide mensonger |
| **Périmé** | données obsolètes à l'écran (modifiées ailleurs) : le conflit est-il visible et récupérable ? |
| **Destructif** | action irréversible : confirmation proportionnée, conséquence énoncée |

Chaque état se vérifie **en le provoquant réellement** (principe 9) sur chaque
viewport de référence du projet. La recette ([04_QUALITE.md](04_QUALITE.md))
réutilise exactement cette matrice.

## 5. La grille de sévérité P0→P3

Tout constat design — en chantier, en audit, en recette — est classé par
**conséquence utilisateur réelle**, pas par visibilité :

| Niveau | Définition | Exemples |
|---|---|---|
| **P0 — bloquant** | la tâche est impossible, des données sont perdues, ou l'accès est trompé | action inatteignable sur mobile, saisie perdue sur erreur, action affichée mais refusée |
| **P1 — majeur** | le parcours principal aboutit mais dégradé ou incompris | état vide sans issue, libellé faux, hiérarchie qui cache l'action principale |
| **P2 — mineur** | friction ou incohérence locale, la tâche aboutit normalement | troncature disgracieuse, incohérence de composant entre deux écrans |
| **P3 — cosmétique** | polissage sans effet sur la tâche | alignement, espacement, micro-formulation |

**Format d'un constat** (obligatoire — un constat incomplet n'est pas
triable) : localisation rendue (surface, état, viewport) + localisation code
(`fichier:ligne`) + conséquence utilisateur + **plus petit correctif proposé**.
Les constats sont regroupés en chantiers à périmètres de fichiers **disjoints**
([06_PARALLELISME.md](06_PARALLELISME.md), règle R-1) — jamais corrigés en vrac
dans la session d'audit.

## 6. La hiérarchie d'autorité des décisions design

Quand deux sources se contredisent, l'ordre d'autorité est :

1. **le PO** (arbitrage explicite, consigné) ;
2. **une preuve vérifiée** (observation réelle, mesure) ;
3. **les invariants et la guidance gelés du repo** (§1, cadrage) ;
4. **les décisions consignées** (`D-xxx`) ;
5. **les patterns adjacents du code livré** (preuve de l'existant — principe 5) ;
6. **les heuristiques générales de design** (conventions d'écosystème).

Un agent qui justifie un choix par le niveau 6 alors qu'un niveau supérieur dit
autre chose est en faute — même logique que la hiérarchie des sources de vérité
documentaire ([02_ARTEFACTS.md](02_ARTEFACTS.md)).

---

**Crédits.** Cette méthode généralise la méthode design codifiée du projet
pilote, elle-même adaptée d'un article de Vercel sur l'enseignement du design
produit aux agents (« teaching agents product design ») — la structure
invariants gelés / dix principes / grille P0→P3 vient de là, éprouvée sur un
audit UX complet et une recette exhaustive du pilote.
