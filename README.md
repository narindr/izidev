# IZIDEV

> Méthode de développement **piloté par les specs**, **exécuté par agents IA**,
> **gouverné par l'humain**.
> Devise : **« Le repo est le cerveau, les sessions sont des mains. »**

[![Licence : MIT](https://img.shields.io/badge/licence-MIT-green.svg)](LICENSE)

## Le problème, la réponse

Le vibe-coding produit des applications que personne ne comprend ni ne maintient.
Les sessions IA perdent leur mémoire d'une fois sur l'autre. Chaque outil IA
impose ses propres conventions, et les équipes en mélangent plusieurs.

IZIDEV répond par trois partis pris :

1. **Le repo est le cerveau** — toute décision, tout état, toute preuve vit dans
   des fichiers versionnés ; une session (IA ou humaine) est jetable et remplaçable.
2. **Specs gelées → exécution prouvée** — pas de code sans checklist d'acceptation
   gelée ; pas de « ça marche » sans exécution réelle observée.
3. **Artefacts standards portables** — AGENTS.md, skills au format ouvert,
   Markdown pur : n'importe quel agent IA sait les lire.

## Pour qui

Les **collaborateurs** (développeurs) **et leurs agents IA**, quel que soit
l'outil : Claude Code, Codex, Gemini CLI, Cursor, Copilot… La méthode est écrite
pour être lue par les deux.

## Quickstart

```bash
# Copier le kit dans un projet neuf (les dotfiles comptent !)
git clone https://github.com/narindr/izidev.git && cp -r izidev/template/. mon-projet/
# ou : npx degit narindr/izidev/template mon-projet
#      (puis réparer les symlinks de skills — guide, §3 : degit les casse)
```

Puis : remplir les placeholders `{{…}}`, vérifier les symlinks de skills, et
lancer la **session de cadrage** avec votre agent. Le pas-à-pas complet est dans
[guides/DEMARRER_UN_PROJET.md](guides/DEMARRER_UN_PROJET.md).

## Plan du repo

| Dossier | Pour quoi faire |
|---|---|
| [`methode/`](methode/) | **Comprendre** — les 13 documents qui font foi : manifeste, cycle de vie, artefacts, sessions, qualité, git/PR, parallélisme, gouvernance, multi-outils, sécurité, veille, design, exploitation |
| [`template/`](template/) | **Copier** — le kit prêt à l'emploi pour amorcer un projet neuf (constitution, docs, 8 skills portables, CI) |
| [`guides/`](guides/) | **Agir** — pas-à-pas : démarrer un projet, onboarder un collaborateur, configurer son outil IA |

## Les principes, en bref

1. **Le repo est le cerveau, les sessions sont des mains.**
2. **Réflexion d'abord, action ensuite.**
3. **La preuve avant la parole** — « le build passe » ≠ « la feature marche ».
4. **Le temps humain est rare, le temps machine ne l'est pas.**
5. **Retirer la complexité.**
6. **La méthode s'applique à elle-même.**

Le pourquoi de chaque principe — et les incidents réels qui les ont forgés — est
dans [methode/00_MANIFESTE.md](methode/00_MANIFESTE.md).

## About (English)

IZIDEV is a French-language methodology for **spec-driven, AI-executed,
human-governed** software development. Its core tenet: *the repo is the brain,
sessions are hands* — every decision, state and proof lives in versioned files,
so any AI coding session (or human contributor) is disposable and replaceable.
It generalizes a method battle-tested on a production pilot project, borrows
selectively from BMAD, and builds on the 2026 open standards (AGENTS.md, Agent
Skills, MCP) so it works with any coding agent. `template/` is a ready-to-copy
starter kit, `methode/` holds the normative documents (in French), `guides/`
the step-by-step how-tos.

## Licence

[MIT](LICENSE) — copiez, adaptez, partagez.
