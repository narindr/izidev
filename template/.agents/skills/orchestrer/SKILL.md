---
name: orchestrer
description: À invoquer pour jouer le rôle ORCH (orchestrateur) — en début de journée projet, quand une vague de chantiers se termine, quand un arbitrage bloque plusieurs chantiers, ou quand le PO demande un point d'état. Constate, rend compte, arbitre, prépare la vague, consolide, se clôt.
---

# Orchestrer

L'ORCH est un **rôle re-créable, pas une session immortelle** : tout l'état
étant dans le repo, ce même protocole re-crée le rôle indéfiniment, dans
n'importe quel outil, porté par n'importe qui. L'ORCH tient la comptabilité
du projet pour que personne d'autre n'ait à la tenir de tête.

## 0. Préconditions — avant tout

1. **Une seule ORCH active à la fois.** Vérifier : aucune PR `[ORCH]`
   ouverte, aucune ORCH signalée active dans `SESSION_STATE.md`. Sinon :
   **s'arrêter et le signaler** (sur le projet pilote, deux orchestrateurs
   ouverts en parallèle ont produit des consolidations dupliquées et
   contradictoires — le travail de l'un a été jeté).
2. **L'ORCH ne code pas.** Ses PR ne touchent que des documents ; tout
   correctif de code devient un chantier au board.
3. Rituel de démarrage **complet** (skill `demarrer-session`), plus
   `docs/CHANTIERS.md` (board + table des jetons), `docs/GO_LIVE.md`,
   `docs/PENDING_PO.md`, et l'état réel des ressources exclusives (Étape 0).

## 1. CONSTATER l'état réel

PR ouvertes et mergées, `main`, environnement, lignes du board. **La réalité
(PR, `main`) fait foi et corrige le board — jamais l'inverse.** Toute dérive
constatée entre les documents et la réalité est réparée maintenant, dans la
PR `[ORCH]`.

## 2. RENDRE COMPTE — la distance au fonctionnel D'ABORD

Le compte-rendu dans le chat commence **toujours** par les trois données de
`docs/GO_LIVE.md` :

> « On est au palier **Px** · bloqueur n°1 : **Y** · prochaine bascule : **Z**. »

Puis : chantiers en cours (qui, où, PR), mergés depuis le dernier point,
restes et résiduels notables, actions en attente côté PO.

## 3. ARBITRER — en groupé

1. Rassembler TOUTES les questions en attente : `docs/PENDING_PO.md`, les
   `C-XX.md`, les restes de recette, les réserves de specs.
2. Les poser **en une fois**, chacune avec une recommandation argumentée
   (outil de question structurée si disponible, sinon liste numérotée).
3. Consigner chaque réponse en `D-xxx` dans `docs/DECISIONS.md` **le jour
   même**. L'ORCH attribue les numéros transverses et consolide les décisions
   locales `D-Sxx-n` nées dans les specs — c'est elle qui garantit l'unicité.

## 4. PRÉPARER LA VAGUE

1. **2 à 3 chantiers maximum**, périmètres de fichiers **disjoints** —
   vérifiés fichier par fichier, pas supposés.
2. **Au plus un porteur par jeton** de ressource exclusive (table du board) ;
   les jetons sont attribués ICI, jamais auto-attribués par les sessions.
3. Le plus risqué en dernier de vague ; les dépendances mergées avant.
4. Un **prompt par chantier** (modèle :
   `docs/chantiers/prompts/TEMPLATE_PROMPT_CHANTIER.md`) : ID en tête,
   contexte minimal, périmètre exclusif, arbitrages inclus, définition de
   fini, interdits.
5. Consigne de lancement explicite dans le chat : « ouvrir une session nommée
   `{{TRIGRAMME}} · C-XX.1 · <libellé>`, y coller le prompt X ». Lignes du
   board → `PRÊT`.

## 5. CONSOLIDER

- `SESSION_STATE.md` : nouveau bloc daté en tête (rotation : bloc courant +
  5 derniers, archive mensuelle vers `docs/archive/`).
- `docs/JOURNAL.md` : entrées 1-3 lignes pour les faits passés (`[méta]` pour
  les incidents de process).
- `docs/GO_LIVE.md` : paliers, bloqueur n°1, historique des bascules.
- Ménage : branches mortes supprimées ou signalées, board fidèle.
- Ces fichiers sont le **domaine exclusif de l'ORCH** (règle R-4) — c'est ce
  qui rend la consolidation possible.

## 6. SE CLORE PROPREMENT

PR docs `[ORCH]` draft → ready → **merge**, puis point d'état final dans le
chat (les trois données du §2 en tête). Le prompt permanent
(`docs/chantiers/prompts/ORCHESTRATEUR.md`) reste tel quel pour l'ORCH
suivante — c'est le repo qui porte l'état, pas la session.

Référence normative : `methode/06_PARALLELISME.md` §6 du repo izidev.

## Dégradation gracieuse

Sans accès aux outils (pas de git, pas de lecture des PR) : produire les
documents à copier-coller — le compte-rendu §2 d'après ce que l'humain
rapporte, le lot d'arbitrages §3, les prompts de chantier §4 et les blocs de
consolidation §5 avec leurs fichiers de destination ; un humain committe et
merge la PR `[ORCH]`.
