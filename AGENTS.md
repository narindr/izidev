# AGENTS.md — travailler SUR le repo izidev

> Source unique pour tout agent (IA ou humain) qui modifie **ce repo-ci**.
> Ce repo EST la méthode : il s'applique à lui-même. Les wrappers d'outil
> ([CLAUDE.md](CLAUDE.md)) ne font que pointer ici — zéro duplication.
> Pour appliquer la méthode à un **projet**, ne partez pas d'ici :
> copiez [template/](template/) et suivez [guides/DEMARRER_UN_PROJET.md](guides/DEMARRER_UN_PROJET.md).

## §0 — Principe méta

**La méthode s'applique à elle-même.** Toute évolution d'izidev suit izidev :
décision consignée, PR draft d'abord, preuve avant merge. Le fond des principes
est dans [methode/00_MANIFESTE.md](methode/00_MANIFESTE.md).

## §1 — Rituel de démarrage

1. [SESSION_STATE.md](SESSION_STATE.md) — état courant unique.
2. [docs/DECISIONS.md](docs/DECISIONS.md) — décisions de conception `M-xxx`.
3. `tail -30 docs/JOURNAL.md` + `git log --oneline -10` + `git status`.

## §2 — Hiérarchie des sources de vérité

| Sujet | Qui fait foi |
|---|---|
| Règles de la méthode | `methode/` (00 → 12) — **le normatif** |
| Kit copiable | `template/` — DOIT rester conforme à `methode/` |
| Vulgarisation, pas-à-pas | `guides/` — subordonnés à `methode/` |
| État courant du repo | [SESSION_STATE.md](SESSION_STATE.md) |
| Décisions de conception | [docs/DECISIONS.md](docs/DECISIONS.md) (`M-xxx`) |
| Chronologie | [docs/JOURNAL.md](docs/JOURNAL.md) (append-only) |

**Un document subordonné qui contredit sa source canonique est en faute** : on
suit `methode/`, on corrige le subordonné — dans la même PR.

## §3 — Règles de modification

1. **Toute modification de la méthode suit la méthode** : décision `M-xxx`
   consignée dans [docs/DECISIONS.md](docs/DECISIONS.md) **le jour même**,
   entrée dans [docs/JOURNAL.md](docs/JOURNAL.md), PR à l'appui.
2. **Jamais de push direct sur `main`.** PR systématique, **draft d'abord** ;
   merge quand la CI est verte et la PR relue.
3. **Règle de cohérence** : tout changement de règle dans `methode/` se
   répercute dans `template/` et `guides/` **dans la MÊME PR** — jamais de
   décalage entre le normatif et le kit.
4. **Une information = UN document canonique** : on LIE (lien relatif), on ne
   recopie pas.
5. Tout fait daté sur un outil externe (qui lit quoi, quelle version) cite une
   source datée — règle de veille ([methode/10_VEILLE.md](methode/10_VEILLE.md)).

## §4 — Interdits

- ❌ Anglais dans `methode/`, `template/` et `guides/` — français intégral
  (M-001) ; seules exceptions : les anglicismes d'outillage (repo, PR, merge,
  skill…) et la section « About » du README.
- ❌ Duplication de contenu entre documents.
- ❌ Lien vers un fichier du repo autrement qu'en **relatif** Markdown — la CI
  les vérifie ([.github/workflows/ci.yml](.github/workflows/ci.yml)). Les URLs
  de sources externes datées restent permises : la veille les exige.
- ❌ Désactiver ou affaiblir un garde-fou CI « pour aller plus vite » : on en
  AJOUTE, on n'en retire jamais.
- ❌ Affirmer qu'une capacité d'un outil externe existe sans source datée.
- ❌ Personas nommées, emphase criée, remplissage marketing (style de la méthode).

## §5 — En cas de doute

Un point de méthode ambigu ne se tranche pas en solo dans un coin de fichier :
poser la question au mainteneur (PR ou issue), consigner la réponse en `M-xxx`.
