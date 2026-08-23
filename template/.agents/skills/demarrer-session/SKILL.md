---
name: demarrer-session
description: À invoquer au tout début de chaque session de travail sur le projet, avant toute lecture de code et toute action — exécute le rituel de démarrage IZIDEV (court par défaut, complet en début de chantier ou d'orchestration), vérifie le claim anti-doublon en mode chantier et produit un résumé d'état plus un plan de session.
---

# Démarrer une session

Le repo est le cerveau, les sessions sont des mains : cette session ne sait
rien tant qu'elle n'a pas lu l'état versionné. Ce rituel est la première
action de la session — **rien d'autre avant**.

## 1. Identifier le rôle de la session

Le rôle est normalement donné par le prompt de lancement (son titre commence
par l'ID : `C-XX`, `ORCH-n`…). S'il est ambigu, le demander avant de continuer.

| Rôle | Fait | Ne fait pas |
|---|---|---|
| **Chantier** (`C-XX.n`) | construit dans son périmètre exclusif, prouve, merge | écrire dans les fichiers d'état globaux |
| **ORCH** | constate, rend compte, arbitre, prépare, consolide | coder |
| **Étude / audit** | lit, analyse, produit un rapport | modifier le code |
| **Recette** | déroule la grille de recette | corriger au-delà du trivial |
| **Séance avec le PO** | exécute sous GO donné en direct | agir sans GO explicite |

## 2. Rituel court (toute session, toujours)

1. Lire `SESSION_STATE.md` (racine) — l'état courant unique ; le bloc daté le
   plus récent dit où en est le projet et ce qui est « à lancer ».
2. Lire la spec ou le chantier actif : `docs/specs/…` et/ou
   `docs/chantiers/C-XX.md`.

## 3. Rituel complet (en plus : début de chantier, session ORCH, reprise après longue interruption)

3. `docs/DECISIONS.md` — les décisions qui bornent le travail (ne jamais
   re-trancher une décision consignée sans la re-consigner).
4. `docs/cadrage/` — au minimum les documents du sujet traité.
5. `tail -50 docs/JOURNAL.md` + `git log --oneline -10` + `git status`.

## 4. En plus, en mode chantier

6. `docs/CHANTIERS.md` — le protocole (six règles R-1…R-6), la table des
   jetons, et SA ligne du board.
7. **Claim anti-doublon** : si la ligne du board est déjà `EN COURS` avec une
   PR draft ouverte par quelqu'un d'autre, **s'arrêter immédiatement et le
   signaler dans le chat** — un chantier = UNE seule session vivante à la fois.

## 5. Étape 0 — ressources exclusives (session qui en touche une : jeton porté ou écriture R-3 déclarée ; toute ORCH)

Re-vérifier l'état **réel** de chaque ressource exclusive concernée (base de
données, déploiement, suite e2e…) par l'outillage disponible, avant tout
travail. **Si l'outillage est indisponible : s'arrêter et le dire** — on ne
travaille jamais à l'aveugle sur une ressource partagée.

## 6. Sortie obligatoire (dans le chat, avant d'agir)

1. **Résumé d'état** (5 à 10 lignes) : où en est le projet (dernier bloc de
   `SESSION_STATE.md`), PR ouvertes pertinentes, décisions récentes qui
   bornent la session, écarts constatés entre les documents et la réalité
   (git, PR) — la réalité fait foi, le signaler.
2. **Plan de session proposé** : l'objectif unique, les étapes, la définition
   de fini (vérifiable), et ce qui est explicitement HORS périmètre. En mode
   chantier : rappeler le périmètre de fichiers exclusif et les jetons portés.

Si la personne qui a lancé la session est présente, elle peut corriger le plan
avant exécution ; sinon le plan posé fait foi et les questions non bloquantes
sont groupées pour plus tard. Toute validation reçue dans le chat sera
re-consignée dans le repo le jour même.

Référence normative : `methode/03_SESSIONS.md` du repo izidev.

## Dégradation gracieuse

Sans accès aux outils (pas de terminal, pas de lecture de fichiers), produire
le document à copier-coller : la liste ordonnée des fichiers à lire (§2-§4) et
le gabarit du résumé d'état + plan de session (§6), pour qu'un humain exécute
le rituel et colle les contenus dans le chat.
