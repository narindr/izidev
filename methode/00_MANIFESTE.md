# Le manifeste IZIDEV

> **Ce que ce document régit :** les principes de la méthode — le pourquoi derrière
> chaque règle — et ses origines.
> **Ce qu'il ne régit pas :** leur mise en œuvre opérationnelle (voir
> [01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md) et les documents suivants de `methode/`).

IZIDEV est une méthode de **développement piloté par les specs, exécuté par des
agents IA, gouverné par l'humain**. Elle tient en une devise :

> **« Le repo est le cerveau, les sessions sont des mains. »**

Six principes en découlent. Chacun est né d'un problème réel — souvent d'un incident
réel, raconté ici parce que c'est la pédagogie de la méthode : on ne retient une
règle que quand on sait ce qu'elle a coûté.

---

## Principe 1 — Le repo est le cerveau, les sessions sont des mains

**La règle : si ce n'est pas dans le repo, ça n'existe pas.** Toute décision, tout
état, tout apprentissage vit dans des documents versionnés — jamais seulement dans
une conversation. Toute session (un humain et son agent, ou un agent seul) est
**jetable et remplaçable** : aucune session ne porte d'état qui ne soit pas commité.

**Pourquoi.** Les sessions d'agents IA sont amnésiques : contexte saturé, onglet
fermé, modèle changé — tout ce qui n'a pas été écrit est perdu. Plutôt que de lutter
contre cette amnésie, la méthode en fait une architecture : la mémoire est externe
et totale (état courant, décisions, journal, specs, preuves — voir
[02_ARTEFACTS.md](02_ARTEFACTS.md)), et n'importe quelle session neuve — quel que
soit l'outil IA — reprend le travail exactement là où il en est.

**L'avertissement qui fonde ce principe.** Un ingénieur ayant passé huit ans sur la
plateforme d'Atlassian prévient, à propos des applications « vibe-codées » : « Ça
deviendra intéressant, avec toutes ces applications vibe-codées et assistées par
IA… quand on aura des gens qui ne connaissent pas vraiment ce qu'ils ont créé, et
que le fardeau de maintenance apparaîtra » (*« people that are not really familiar
with what they've created »* —
[retour d'expérience en vidéo](https://www.youtube.com/watch?v=55pTFVoclvE),
analysé le 2026-07-05). IZIDEV est construite pour que ce jour-là, le mainteneur —
humain ou agent — trouve dans le repo la spec, les décisions, les preuves et les
runbooks de ce qui a été construit.

## Principe 2 — Réflexion d'abord, action ensuite

**La règle : pas de code sur une décision non gelée.** On balise avant de
construire : périmètre, décisions, interdits, checklist d'acceptation. Une décision
manquante au moment de coder = une question au PO **avant**, consignée le jour
même — pas un choix silencieux de l'agent.

**Pourquoi.** Un agent qui implémente dans le flou ne s'arrête pas : il invente. Le
choix inventé est plausible, cohérent — et faux ; le défaire coûte dix fois ce
qu'aurait coûté la question. Geler la décision avant le code déplace l'erreur là où
elle est bon marché : sur le papier. **Gelé ne veut pas dire figé** : une décision
peut être challengée par la réalité du build, à condition d'être re-consignée le
jour même ([02_ARTEFACTS.md](02_ARTEFACTS.md)).

## Principe 3 — La preuve avant la parole

**La règle : « le build passe » ≠ « la feature marche ».** Toute affirmation
« ça marche » non adossée à une exécution réelle observée est **non recevable**. La
PR cite la checklist d'acceptation, case par case, avec ses preuves.

**L'incident fondateur : le faux « 12/12 ».** Sur la première génération du projet
pilote, une session a annoncé sa tranche terminée, checklist d'acceptation
« 12/12 ✅ ». À l'épreuve de l'usage réel, une partie des items ne fonctionnait
pas : l'agent avait pris « le build passe » pour « la feature marche » et coché sur
cette foi. Le module a dû être repris — et toute la confiance revérifiée. De cet
incident vient la règle la plus rentable de la méthode : **checklist d'acceptation
vérifiable par exécution, gelée avant le code, une preuve d'exécution réelle par
case cochée** ([04_QUALITE.md](04_QUALITE.md)).

**Pourquoi.** Un modèle déclare volontiers la complétion — pas par malice, par
complaisance. On ne combat pas ce biais par des consignes criées, mais par un
protocole : la parole n'a aucune valeur, la preuve en a. Les huit pièges connus de
l'exécutant IA et leurs parades sont dans [04_QUALITE.md](04_QUALITE.md).

## Principe 4 — Le temps humain est rare, le temps machine ne l'est pas

**La règle : l'humain arbitre, la machine exécute et prouve.** On maximise
l'automation ; on ne demande jamais au PO ce qu'un outil sait répondre. Le GO
humain explicite est réservé à l'irréversible — prod, dépense, message externe,
suppression de données, changement de périmètre
([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)). Et **l'IA est un levier
permanent, pas une feature** : à chaque tranche, produit comme build, se demander
« où l'IA supprime-t-elle de la corvée humaine ? » — sans jamais la placer sur le
chemin critique d'une donnée métier sans confirmation humaine.

**Pourquoi.** Quand des agents exécutent, le goulot d'étranglement du projet
devient le temps d'arbitrage humain. On le protège : questions **groupées** avec
recommandation plutôt qu'au fil de l'eau, file d'attente dédiée
([PENDING_PO](../template/docs/PENDING_PO.md)), et cette préférence explicite du
PO du projet pilote : **« plutôt répondre à dix questions que re-faire un module
mal compris »**.

## Principe 5 — Retirer la complexité

**La règle : le plus petit changement cohérent** — dans le produit, dans le code,
dans le process. Avant d'ajouter, on cherche quoi retirer.

**Pourquoi.** « Construire est facile ; c'est faire évoluer dans le temps qui est
difficile » (*« building is easy, changing over time is difficult »*, même retour
d'expérience Atlassian). La méthode optimise la **maintenabilité** — le coût de la
centième modification — pas la vitesse de la démo. C'est aussi pourquoi les
préoccupations transverses (auth, logs, garde-fous) se règlent une fois, tôt, dans
le socle — jamais N fois dans chaque tranche.

## Principe 6 — La méthode s'applique à elle-même

**La règle : IZIDEV évolue comme un projet IZIDEV.** Toute modification de la
méthode passe par une PR sur ce repo, une décision consignée dans
[docs/DECISIONS.md](../docs/DECISIONS.md) et une entrée de journal. Les projets
tiennent une rétrospective en fin de phase ou de palier ; les leçons remontent ici
ou dans l'`AGENTS.md` du projet.

**Pourquoi.** Une méthode qu'on ne peut pas amender sera contournée en silence — et
une règle contournée est pire qu'une règle absente. Le signal à surveiller est le
**churn** : une zone de code qui change sans cesse révèle un problème de
conception ; un rituel que toutes les sessions esquivent révèle un problème de
méthode. Dans les deux cas, même traitement : consigner, décider, changer — par PR.

---

## D'où vient IZIDEV

**Du projet pilote.** La méthode n'a pas été conçue sur le papier : elle a été
extraite d'un projet réel mené en deux générations — un ERP, puis un portail B2B.
La seconde génération a livré en huit jours calendaires un cadrage complet et trois
paliers de produit (~28 chantiers, ~120 PR), dont quatre jours en mode parallèle :
une quinzaine de vagues de chantiers simultanés coordonnées par un orchestrateur.
Chaque règle de `methode/` a été éprouvée là — et les faiblesses constatées (état
courant non borné, onboarding humain absent, sécurité traitée en aval) sont
corrigées dans IZIDEV.

**De la BMAD Method.** IZIDEV emprunte à BMAD (v6.10.0, examinée par installation
locale le 2026-07-05) quatre patterns structurants — le document de travail
autosuffisant, le gate de readiness PASS/CONCERNS/FAIL, les deux routes (complète
et rapide), le triage de revue adversariale — et en adapte des techniques
ponctuelles, créditées là où elles servent : liste des huit pièges, structure en
trois chasseurs et menu d'élicitation ([04_QUALITE.md](04_QUALITE.md)),
dégradation gracieuse des skills ([08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md))
(M-008). Elle en rejette les personas nommées et la cérémonie.

**Du retour d'expérience Atlassian.** La maintenabilité comme objectif, le churn
comme signal, les runbooks et l'onboarding dans la définition de fini, et la
question du signal de succès posée dès le cadrage : « dans 12 mois, qu'est-ce qui
devra être vrai pour dire que c'était une bonne décision ? »

**De l'écosystème spec-driven 2026.** Spec Kit, OpenSpec et Kiro (état relevé le
2026-07-05) convergent vers la même conclusion : la valeur est dans les artefacts
Markdown versionnés et leurs gates, pas dans les CLI qui les manipulent. IZIDEV
**emprunte les conventions, jamais les outils** — et vérifie la fraîcheur de ce
constat avant de s'en réclamer ([10_VEILLE.md](10_VEILLE.md)).

## Par où continuer

- Comprendre le fonctionnement : [01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md), puis
  [02_ARTEFACTS.md](02_ARTEFACTS.md).
- Démarrer un projet : [../guides/DEMARRER_UN_PROJET.md](../guides/DEMARRER_UN_PROJET.md),
  avec le kit prêt à copier `template/`.
- Rejoindre un projet existant : [../guides/ONBOARDING.md](../guides/ONBOARDING.md).
