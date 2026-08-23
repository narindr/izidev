# Les sessions : l'unité de travail jetable

> **Ce que ce document régit** : le cycle de vie d'une session de travail —
> rôles, rituel de démarrage, conduite, rituel de clôture, saturation de
> contexte, nommage, choix du modèle.
> **Ce qu'il ne régit pas** : la coordination de plusieurs sessions simultanées
> (voir [06_PARALLELISME.md](06_PARALLELISME.md)), le workflow git et PR
> (voir [05_GIT_PR.md](05_GIT_PR.md)), le contenu des artefacts lus et écrits
> (voir [02_ARTEFACTS.md](02_ARTEFACTS.md)).

## 1. Ce qu'est une session

Une **session** est une conversation de travail avec un agent IA — ou une
séquence de travail d'un collaborateur — bornée dans le temps et dans le
contexte. La méthode repose sur un renversement : **le repo est le cerveau,
les sessions sont des mains.**

1. **Toute session est jetable et remplaçable.** Elle peut mourir à tout
   instant (crash, saturation, fermeture) sans rien faire perdre au projet.
2. Corollaire : **aucune session ne porte d'état qui ne soit pas commité.**
   Une décision prise en session et non consignée n'existe pas
   ([00_MANIFESTE.md](00_MANIFESTE.md), principe 1).
3. **Une session a UN rôle déclaré.** Les rôles usuels :

| Rôle | Fait | Ne fait pas |
|---|---|---|
| **Chantier** (`C-XX.n`) | construit dans son périmètre exclusif, prouve, merge | écrire dans les fichiers d'état globaux (règle R-4, [06](06_PARALLELISME.md)) |
| **ORCH** | constate, rend compte, arbitre, prépare les vagues, consolide | coder |
| **Étude / audit** | lit, analyse, produit un rapport | modifier le code |
| **Recette** | déroule la grille de recette ([04](04_QUALITE.md)) | corriger au-delà du trivial |
| **Séance avec le PO** | exécute sous GO donné en direct (actions de masse) | agir sans GO explicite |

## 2. Rituel de démarrage

Le rituel est **court par défaut** : son coût doit rester inférieur à la
valeur de la session (leçon du projet pilote, où la relecture intégrale de
tous les documents à chaque session a fini par peser plus que le travail).

**Rituel court** (toute session) :

1. `SESSION_STATE.md` — l'état courant unique.
2. La spec ou le chantier actif (`docs/specs/`, `docs/chantiers/C-XX.md`).

**Rituel complet** (début de chantier, session ORCH, reprise après une longue
interruption) — s'ajoutent :

3. `docs/DECISIONS.md` — les décisions qui bornent le travail.
4. `docs/cadrage/` — le cadrage gelé (au minimum les documents du sujet).
5. `tail -50 docs/JOURNAL.md` + `git log --oneline -10` + `git status`.

**En mode chantier** — s'ajoutent encore :

6. Le protocole et le board `docs/CHANTIERS.md`, SA ligne du board, et le
   **claim anti-doublon** : vérifier qu'aucune autre session vivante ne porte
   déjà ce chantier ; si c'est le cas, s'arrêter et le signaler
   ([06_PARALLELISME.md](06_PARALLELISME.md)).

**Étape 0** (sessions touchant une ressource exclusive, sessions ORCH) :
re-vérifier l'état **réel** de la ressource (base, déploiement, suite e2e) par
l'outillage avant tout travail. **Si l'outillage est indisponible : s'arrêter
et le dire** — on ne travaille jamais à l'aveugle sur une ressource partagée.

La sortie du rituel est un résumé d'état + un plan de session proposé. Le
skill [demarrer-session](../template/.agents/skills/demarrer-session/SKILL.md)
du kit exécute ce rituel.

## 3. Conduite de session

1. **Une session = un objectif déclaré.** Le prompt de chantier (ou le plan
   proposé en sortie de rituel) fixe la mission, le périmètre et la définition
   de fini. Hors périmètre : on signale, on ne fait pas.
2. **Paralléliser EN INTERNE d'abord.** Une session sait lancer des
   sous-agents (lectures parallèles, revues, recherches — capacités par outil :
   [08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md)). **Ne pas sur-découper le
   travail en sessions séparées** : des sessions distinctes ne se justifient
   que pour un vrai parallélisme de périmètres disjoints
   ([06_PARALLELISME.md](06_PARALLELISME.md)).
3. **Commit + push ≤ 30 minutes quand du code change** — l'assurance-vie de
   la session ([05_GIT_PR.md](05_GIT_PR.md)).
4. **Toute validation donnée dans le chat est re-consignée dans le repo le
   jour même** (décision datée, retour daté). Le PO relit dans le chat, pas
   dans le repo : ce qui n'est pas re-consigné meurt avec la session — le
   projet pilote a perdu ainsi des validations visuelles restées dans des
   conversations closes.
5. Les questions au PO sont **groupées, avec recommandation** — pas de
   micro-questions dispersées au fil de l'eau
   ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)).

## 4. Rituel de clôture

Dans l'ordre :

1. **Mettre à jour les artefacts de son rôle** : un chantier met à jour SON
   `C-XX.md` (état, preuves, résiduels) ; une ORCH consolide
   `SESSION_STATE.md`, `JOURNAL.md` et `GO_LIVE.md` ; une session hors
   chantier met à jour `SESSION_STATE.md` + une entrée de `JOURNAL.md`.
2. **Commit + push** ; la PR reflète l'état exact (draft si inachevé).
3. **Coller le prompt de reprise DANS LE CHAT** — voir ci-dessous.

**Le prompt de reprise est un livrable de clôture obligatoire, même si la
session se termine sur un blocage.** Règle posée par le PO du projet pilote
dès la première semaine et re-rappelée plusieurs fois : c'est elle qui rend
les sessions réellement jetables. Le prompt vit à DEUX endroits — dans le
fichier d'état (`C-XX.md` ou `SESSION_STATE.md`) ET collé dans le chat, car
c'est depuis le chat que la session suivante est lancée.

Structure imposée (auto-suffisant : une session neuve qui ne sait RIEN doit
pouvoir reprendre) :

```
# {{TRIGRAMME}} · C-XX.(n+1) · <libellé>       ← titre de la future session
LIRE D'ABORD : <fichiers exacts, avec leurs §>
CONTEXTE : <projet, chantier, où on en est — 3 lignes max>
ÉTAT EXACT : <branche, PR, dernier commit, checklist §X.Y cochées/restantes>
PROCHAINE ACTION : <la première tâche concrète, vérifiable>
GARDE-FOUS : <interdits, périmètre exclusif, jetons applicables>
À LA FIN : mettre à jour C-XX.md + recoller ce prompt dans le chat.
```

Le skill [clore-session](../template/.agents/skills/clore-session/SKILL.md)
du kit exécute ce rituel.

## 5. Saturation de contexte : normale, pas un échec

Le contexte d'une session est fini ; le saturer en travaillant est **le
fonctionnement nominal**, pas un incident.

1. Aux premiers signes (réponses qui oublient le début, relectures répétées) :
   **clore proprement** — rituel de clôture complet, prompt de reprise
   `C-XX.(n+1)`.
2. Le dernier commit laisse `C-XX.md` à jour ; la PR draft reste ouverte.
3. La session suivante s'appelle `C-XX.(n+1)` : même chantier, main neuve.
   Elle colle le prompt de reprise et repart — sans archéologie.

## 6. Nommage portable

Schéma unique, portable à tout projet — le préfixe est le trigramme du repo :

| Objet | Format | Exemple |
|---|---|---|
| Session de chantier | `{{TRIGRAMME}} · C-XX.n · <libellé>` | `PRJ · C-02.1 · import clients` |
| Session ORCH | `{{TRIGRAMME}} · ORCH-n · <libellé>` | `PRJ · ORCH-3 · vague 4` |
| Branche | convention du projet, ID inclus | `feat/c-02-import-clients` |
| PR | `[C-XX] <titre>` | `[C-02] Import des clients` |

**Chaque prompt de chantier commence par son ID** : même si la session est mal
nommée, elle se sait `C-XX`. Le détail (statuts du board, règles de branche —
certains outils imposent leur propre préfixe) est dans le kit :
[template/docs/CHANTIERS.md](../template/docs/CHANTIERS.md).

## 7. Adapter le modèle à la profondeur de la tâche

Le modèle (et son coût) se choisit par rôle de session, pas par habitude :

| Tâche | Modèle |
|---|---|
| Étude, audit, cadrage, arbitrage complexe | le plus capable disponible |
| Chantier cadré (spec gelée, périmètre clair) | un modèle rapide suffit |
| Orchestration (constat, consolidation, préparation de vague) | intermédiaire |

Deux corollaires : le choix se **note** (board, prompt de chantier) pour que
le résultat soit interprétable ; et le prompt s'**adapte au modèle** — un
modèle très capable a besoin de moins de prescription, un modèle rapide a
besoin d'une checklist plus serrée.
