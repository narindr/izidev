# Le multi-outils IA

> **Ce que ce document régit :** comment les artefacts IZIDEV restent lisibles et
> exécutables par n'importe quel agent IA — les standards ouverts sur lesquels la
> méthode s'appuie, les choix de structure du kit (`AGENTS.md`, shims, skills,
> MCP) et les capacités agentiques que la méthode exploite.
> **Ce qu'il ne régit pas :** le mode d'emploi détaillé de chaque outil (voir
> les guides par outil : [claude-code](../guides/outils/claude-code.md),
> [codex](../guides/outils/codex.md), [gemini-cli](../guides/outils/gemini-cli.md),
> [autres-outils](../guides/outils/autres-outils.md)), ni la règle de fraîcheur
> qui gouverne tout ce chapitre (voir [10_VEILLE.md](10_VEILLE.md)).

**Tous les faits d'outillage de ce document sont datés de juillet 2026** (sources
consultées le 2026-07-05). C'est le document le plus périssable de `methode/` :
avant de s'appuyer sur l'un de ces faits, appliquer la règle de veille —
re-vérifier, dater, consigner ([10_VEILLE.md](10_VEILLE.md)).

## 1. Pourquoi la méthode est indépendante de l'outil

Le principe 1 du [manifeste](00_MANIFESTE.md) rend le multi-outils presque
gratuit : puisque **tout l'état vit dans le repo en Markdown versionné**, aucun
document de la méthode n'appartient à un outil. Un collaborateur sous Claude
Code, un autre sous Codex, un troisième sous Cursor lisent les mêmes specs, le
même board, les mêmes décisions. Ce qui reste à régler — et que ce document
règle — c'est le **point d'entrée** : où chaque outil va chercher ses
instructions, ses procédures et son outillage.

## 2. Les trois standards ouverts (état juillet 2026)

En juillet 2026, l'écosystème a convergé vers trois standards, tous trois
hébergés par l'**Agentic AI Foundation (AAIF)** de la Linux Foundation, créée le
9 décembre 2025 (membres Platinum : AWS, Anthropic, Block, Bloomberg, Cloudflare,
Google, Microsoft, OpenAI — communiqué Linux Foundation du 2025-12-09).

1. **`AGENTS.md`** — le « README pour agents » : les instructions projet en
   Markdown libre, sans champ obligatoire ni frontmatter. Lu nativement par ~25
   outils, dont Codex (format principal), Gemini CLI (fallback natif),
   Cursor, GitHub Copilot, VS Code, Windsurf/Devin, Zed, Jules
   (liste sur agents.md, consultée le 2026-07-05). Adoption mesurée le même
   jour : **111 200 repos GitHub** avec un `AGENTS.md` à la racine.
2. **Agent Skills (`SKILL.md`)** — le format portable des procédures : un
   dossier par skill, un `SKILL.md` avec frontmatter YAML `name` +
   `description`, corps en Markdown. Standard ouvert publié par Anthropic
   (agentskills.io), adopté par ~40 produits dont Claude Code, Codex, Gemini
   CLI, Cursor, Copilot/VS Code (showcase agentskills.io, 2026-07-05). Codex a
   même **déprécié ses custom prompts au profit des skills**
   (developers.openai.com/codex/custom-prompts, 2026-07-05).
3. **MCP (Model Context Protocol)** — le protocole d'outillage universel :
   97 millions de téléchargements SDK par mois, 10 000+ serveurs actifs,
   support first-class dans tous les agents de code majeurs (chiffres au
   2025-12-09, blog.modelcontextprotocol.io).

### L'exception : Claude Code ne lit pas `AGENTS.md`

C'est le point de friction n° 1 de l'écosystème. La doc officielle Anthropic
(code.claude.com/docs/en/memory, consultée le 2026-07-05) l'écrit : *« Claude
Code reads `CLAUDE.md`, not `AGENTS.md` »* — et recommande elle-même le
correctif : un `CLAUDE.md` contenant l'import `@AGENTS.md` (méthode privilégiée ;
le symlink fonctionne aussi mais casse sous Windows sans droits admin). Le
pattern est massivement adopté : **27 392 fichiers `CLAUDE.md` contenant
`@AGENTS.md`** sur GitHub (mesure du 2026-07-05).

## 3. Comment IZIDEV exploite ces standards

Principe : **une seule source de vérité par nature de contenu ; un wrapper mince
uniquement là où un outil ne lit pas le standard.** Le kit
([template/](../template/AGENTS.md)) applique les règles suivantes :

1. **`AGENTS.md` = la constitution, source unique** — ≤ 200 lignes, **Markdown
   pur** : pas de syntaxe `@import` dedans (seuls Claude Code et Gemini CLI la
   comprennent), pas de frontmatter, pas d'extension propriétaire. Pour le
   contenu long : un lien relatif avec l'instruction explicite **« lis ce
   fichier avant de… »** — pattern compris par tous les agents, qui savent tous
   ouvrir un fichier qu'on leur désigne.
2. **`CLAUDE.md` = un shim** ([template/CLAUDE.md](../template/CLAUDE.md)) :
   `@AGENTS.md` plus quelques lignes de rappel. **Zéro règle propre** — un
   wrapper qui contredit sa source est en faute
   ([02_ARTEFACTS.md](02_ARTEFACTS.md)).
3. **Pas de `GEMINI.md` par défaut** : Gemini CLI lit `AGENTS.md` nativement en
   fallback (si `GEMINI.md` et `AGENTS.md` coexistent, `GEMINI.md` a priorité ;
   le nom est configurable via `context.fileName` — docs Gemini CLI,
   2026-07-05). N'en créer un que pour des instructions Gemini-only.
4. **Les skills vivent dans `.agents/skills/`** — le répertoire neutre lu
   nativement par Codex et accepté comme alias prioritaire par Gemini CLI.
   Claude Code ne lit que `.claude/skills/` mais **suit les symlinks** : le kit
   fournit donc les 8 skills dans `.agents/skills/` et des symlinks
   `.claude/skills/<nom> → ../../.agents/skills/<nom>`. Sous Windows ou en
   équipe hétérogène, remplacer les symlinks par une **copie synchronisée**
   (script de sync ; procédure dans
   [guides/DEMARRER_UN_PROJET.md](../guides/DEMARRER_UN_PROJET.md)).
5. **Frontmatter des skills : `name` + `description` seulement** — le strict
   standard agentskills.io. Aucune extension propriétaire (`allowed-tools`,
   contrôle d'invocation…) dans les skills partagés : elles ne seraient lues
   que par un outil.
6. **MCP** : les serveurs du projet sont déclarés dans `.mcp.json` (lu par
   Claude Code) ; la fragmentation restante est la **configuration, pas le
   protocole** — chaque outil a son fichier (`.codex/config.toml`,
   `.gemini/settings.json`, `.cursor/mcp.json`). L'`AGENTS.md` du projet
   documente la commande d'ajout pour les autres outils.
7. **Dégradation gracieuse** (empruntée à BMAD) : chaque skill du kit reste un
   document lisible et autoportant. Si l'outil ne charge pas les skills — ou
   si l'on travaille dans un simple chat web — **le contenu du SKILL.md se
   colle tel quel comme prompt**. Aucune procédure de la méthode n'exige une
   capacité propriétaire pour être exécutée.

## 4. Tableau de compatibilité (juillet 2026)

| Outil | Lit `AGENTS.md` ? | Instructions natives | Skills | Config MCP projet |
|---|---|---|---|---|
| **Codex** (OpenAI) | ✅ natif, format principal | `AGENTS.md` (concaténation racine→cwd) | `.agents/skills/` natif | `.codex/config.toml` |
| **Gemini CLI** (Google)¹ | ✅ fallback natif, configurable | `GEMINI.md` (prioritaire s'il existe) | `.agents/skills/` alias prioritaire | `.gemini/settings.json` |
| **Claude Code** (Anthropic) | ❌ — shim `CLAUDE.md` → `@AGENTS.md` | `CLAUDE.md`, `.claude/rules/` | `.claude/skills/` (symlinks suivis) | `.mcp.json` |
| **Cursor** | ✅ racine + sous-répertoires | `.cursor/rules/*.mdc` (scoping fin) | supportés (showcase agentskills.io) | `.cursor/mcp.json` |
| **GitHub Copilot / VS Code** | ✅ nearest-wins | `.github/copilot-instructions.md` + settings | supportés (showcase agentskills.io) | `.vscode/mcp.json` (source secondaire) |
| **Windsurf / Devin** | ✅ racine + nested (règle glob) | `.devin/rules/` | — (non listé sur agentskills.io) | — |

¹ Voir l'alerte de fraîcheur au §6.

Sources : docs officielles de chaque outil, consultées le 2026-07-05
(détail et URL dans les [guides par outil](../guides/outils/autres-outils.md)).
Un outil absent du tableau ? Les artefacts sont du Markdown : coller le contenu
pertinent reste toujours possible.

## 5. Les capacités agentiques que la méthode exploite

Au-delà des fichiers d'instructions, quatre capacités comptent pour IZIDEV.
État constaté le 2026-07-05 sur les quatre grands outils (docs officielles) :

1. **Sous-agents à contexte isolé — disponibles partout.** Les quatre outils
   permettent de définir des sous-agents par fichiers versionnés dans le repo
   (`.codex/agents/` en TOML, parallèles ; `.gemini/agents/*.md` ;
   `.claude/agents/` ; `.cursor/agents/`, jusqu'à 8 en parallèle). Conséquence
   directe : la **revue adversariale en contexte frais**
   ([04_QUALITE.md](04_QUALITE.md)) et le parallélisme interne d'une session
   ([03_SESSIONS.md](03_SESSIONS.md)) sont portables sur les quatre outils.
2. **Questions structurées à l'utilisateur — la vraie ligne de fracture.**
   Claude Code (`AskUserQuestion`, v2.0.21+) et Gemini CLI (`ask_user`, v0.29.0
   du 2026-02-18) les offrent en mode normal ; **Codex** (`request_user_input`)
   et **Cursor** (`AskQuestion`) les **réservent au Plan mode** (issues GitHub
   openai/codex nº 10384/12694/15293 ; forum Cursor). Conséquence : sur Codex
   et Cursor, les arbitrages groupés du PO
   ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)) passent par le Plan
   mode, ou par des questions en texte libre dans le chat — le protocole reste
   le même, seul le canal change.
3. **Hooks de cycle de vie — convergence forte.** Les quatre outils supportent
   des hooks projet capables de bloquer, approuver ou réécrire une action
   (Codex : `hooks.json`, ~10 événements ; Gemini : 11 événements dans
   `settings.json` ; Claude Code : le plus riche, ~30 événements ; Cursor :
   ~20 événements, avec compatibilité annoncée des hooks Claude Code). Les
   garde-fous automatisables d'un projet sont donc portables.
4. **Headless / CI — partout.** Les quatre outils s'exécutent en mode
   non interactif ; la sortie structurée est documentée officiellement pour
   Codex, Gemini CLI et Claude Code (Cursor : headless `cursor-agent -p`
   documenté, formats de sortie non vérifiés sur doc primaire au 2026-07-05).
   Intégrations CI officielles partout, sauf Cursor (pas d'Action officielle
   identifiée au 2026-07-05).

## 6. Alerte de fraîcheur : Gemini CLI → Antigravity CLI

Illustration de la péremption de ce chapitre : le **18 juin 2026**, Gemini CLI
a cessé de servir les tiers gratuit, Google AI Pro et Ultra, remplacé pour ces
usages par **Antigravity CLI** (écrit en Go, non open source, qui conserve
Skills, Hooks, Subagents et Extensions). L'accès Gemini CLI ne subsiste que
pour les licences Gemini Code Assist Standard/Enterprise et via Google
Cloud/Vertex AI (source : developers.googleblog.com, annonce du 2026-06-18).
Toute mention « Gemini CLI » dans ce repo se lit avec cette réserve : vérifier
la licence utilisée, ou viser Antigravity CLI.

## 7. À surveiller

- **Le support natif d'`AGENTS.md` par Claude Code** : demandes communautaires
  massives ouvertes (issues anthropics/claude-code nº 6235 et nº 34235,
  constatées le 2026-07-05). S'il arrive, le shim `CLAUDE.md` du kit devient
  supprimable — une PR sur ce repo le jour venu.
- **La généralisation de `.agents/` comme répertoire neutre**, déjà actée pour
  les skills chez Codex et Gemini CLI.
- **La doc d'Antigravity CLI** (non auditée au 2026-07-05 au-delà de la liste
  des fonctionnalités conservées).

Chacun de ces points suit la règle de veille : pas de mise à jour de ce
document sans source datée et décision consignée
([10_VEILLE.md](10_VEILLE.md)).
