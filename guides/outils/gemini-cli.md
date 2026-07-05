# IZIDEV avec Gemini CLI

> **Faits vérifiés juillet 2026** — docs officielles (geminicli.com/docs et
> github.com/google-gemini/gemini-cli) consultées le 2026-07-05. Ces outils
> changent tous les mois : **re-vérifiez la doc officielle** avant de vous
> appuyer sur un détail, et appliquez la règle de veille
> ([10_VEILLE.md](../../methode/10_VEILLE.md)). La vue d'ensemble multi-outils
> qui fait foi : [08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md).

## ⚠️ Avant tout : l'alerte Antigravity (18 juin 2026)

Le **18 juin 2026**, Gemini CLI a **cessé de servir** les tiers gratuit,
Google AI Pro et Ultra ainsi que les abonnés individuels Gemini Code Assist,
remplacé pour ces usages par **Antigravity CLI** (écrit en Go, non open
source, abonnement Google AI Pro requis — le tier gratuit disparaît).
Antigravity CLI conserve les fonctionnalités critiques : **Agent Skills,
Hooks, Subagents et Extensions** (renommées « plugins »). L'accès Gemini CLI
ne subsiste que pour les licences **Gemini Code Assist Standard/Enterprise**
et via **Google Cloud/Vertex AI** (source : developers.googleblog.com, annonce
du 2026-06-18).

Concrètement : **vérifiez d'abord votre licence.** Ce guide décrit Gemini CLI
(valable pour les licences entreprise) ; la doc détaillée d'Antigravity CLI
n'a pas été auditée au 2026-07-05 au-delà de la liste des fonctionnalités
conservées — les artefacts IZIDEV étant du Markdown et des skills au format
standard, ils restent lisibles, mais re-vérifiez les chemins de configuration.

## 1. Instructions : `AGENTS.md` lu en fallback natif

Doc « gemini-md » du 2026-07-05 :

- Le fichier de contexte par défaut est `GEMINI.md`, mais **`AGENTS.md` est lu
  nativement en fallback** : si les deux coexistent dans un même dossier,
  `GEMINI.md` a priorité ; sinon `AGENTS.md` est chargé. Le kit IZIDEV ne
  fournit **pas** de `GEMINI.md` — il n'y a donc rien à faire : l'`AGENTS.md`
  du projet est lu tel quel. N'en créez un (wrapper) que pour des instructions
  Gemini-only.
- Le nom est configurable : `settings.json` →
  `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` (accepte un tableau).
- **Hiérarchie** : `~/.gemini/GEMINI.md` (global) → répertoire courant et
  ancêtres jusqu'à la racine du projet (marquée par `.git`) → sous-répertoires
  sous le cwd (en respectant `.gitignore`/`.geminiignore`). Tout est
  **concaténé** et envoyé à chaque prompt.
- **Imports** : syntaxe `@fichier.md` supportée — mais l'`AGENTS.md` du kit
  n'en utilise pas, pour rester lisible par les outils qui ne la comprennent
  pas ([08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md) §3).
- **`/memory show | refresh | add`** : affiche et recharge le contexte
  effectivement chargé — **LE** test après installation.

## 2. Skills : `.agents/skills/` en alias natif

Doc skills du 2026-07-05 — ordre de découverte : intégrés → extensions →
utilisateur (`~/.gemini/skills/` **ou l'alias `~/.agents/skills/`**) →
workspace (`.gemini/skills/` **ou l'alias `.agents/skills/`**, ce dernier
**prioritaire**). Le système est explicitement basé sur le standard
agentskills.io.

- Les 8 skills du kit, dans `.agents/skills/`, sont donc **lus sans
  configuration**.
- Activation par l'outil `activate_skill`, avec **confirmation utilisateur** ;
  gestion par `/skills list | enable | disable` ; installation de skills
  externes par `gemini skills install`.
- Test : `/skills list` doit montrer les 8 skills IZIDEV du projet.

## 3. MCP : `.gemini/settings.json`

Doc MCP du 2026-07-05 : serveurs déclarés sous la clé `mcpServers` de
`~/.gemini/settings.json` (utilisateur) **ou `.gemini/settings.json` (projet,
versionnable)**. Transports stdio, SSE et HTTP streamable ; OAuth 2.0 pour les
serveurs distants. Les outils MCP en écriture demandent **confirmation par
défaut** (`trust: true` par serveur pour la lever ; filtres `includeTools` /
`excludeTools`). `/mcp` affiche l'état des serveurs. Un `.mcp.json` de projet
(le format Claude Code) n'est **pas** lu par Gemini CLI : l'`AGENTS.md` du
projet documente la configuration équivalente
([08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md) §3).

## 4. Sous-agents : la revue adversariale en contexte frais

Doc subagents du 2026-07-05 (« Last updated: Jun 8, 2026 ») : sous-agents en
Markdown + frontmatter YAML dans `.gemini/agents/*.md` (projet, partageable)
et `~/.gemini/agents/*.md` — champs `name`, `description`, `tools`, `model`,
`max_turns` (défaut 30)… Chaque sous-agent tourne dans **son propre contexte
isolé** ; pas de récursion. Invocation automatique (selon la `description`) ou
forcée par **`@nom`** en début de prompt ; gestion par `/agents`. Support natif
de la **revue adversariale en contexte frais**
([04_QUALITE.md](../../methode/04_QUALITE.md)) et du parallélisme interne
([03_SESSIONS.md](../../methode/03_SESSIONS.md)).

## 5. Questions structurées : `ask_user` disponible en mode normal

L'outil **`ask_user`** (livré en v0.29.0, le 2026-02-18) pose 1 à 4 questions
par appel — types `choice` (2-4 options, multi-sélection), `text`, `yesno` —
et met l'exécution en pause jusqu'à la réponse. Contrairement à Codex et
Cursor, il fonctionne **hors Plan mode** : les **arbitrages groupés du PO**
([07_ROLES_GOUVERNANCE.md](../../methode/07_ROLES_GOUVERNANCE.md)) passent
directement par ce canal.

## 6. Hooks, permissions, headless, worktrees

- **Hooks** : 11 événements (`SessionStart`, `BeforeTool`, `AfterTool`…)
  configurés dans `settings.json` — priorité projet (`.gemini/settings.json`)
  > utilisateur > système. Capables d'injecter du contexte, bloquer des
  opérations, réécrire des arguments (2026-07-05).
- **Permissions** : `--approval-mode` `default` / `auto_edit` / `yolo` /
  `plan` (lecture seule) ; **5 méthodes de sandbox** (Seatbelt macOS,
  Docker/Podman, Windows `icacls`, gVisor, LXC expérimental), activées par
  `-s`/`--sandbox` ou `GEMINI_SANDBOX`.
- **Headless / CI** : mode headless automatique hors TTY ou via `-p` ;
  sorties `json` et JSONL en streaming ; exit codes dédiés (0, 1, 42, 53) ;
  action officielle **`google-github-actions/run-gemini-cli`** (beta).
  ⚠️ Depuis le 2026-06-18, les pipelines CI fondés sur les tiers retirés
  **cassent** — vérifiez la licence utilisée par votre CI.
- **Worktrees** : flag natif **`--worktree`** (expérimental, introduit en
  v0.36.0 le 2026-04-01) — crée un répertoire isolé sur une branche neuve,
  utile pour plusieurs chantiers sur une même machine
  ([06_PARALLELISME.md](../../methode/06_PARALLELISME.md)).

## 7. Checklist d'installation sur un projet IZIDEV

1. Vérifier la **licence** (alerte Antigravity ci-dessus).
2. Cloner le projet, lancer `gemini` à la racine.
3. `/memory show` → l'`AGENTS.md` du projet apparaît dans le contexte chargé.
4. `/skills list` → les 8 skills IZIDEV ; invoquer `demarrer-session`.
5. Déclarer les serveurs MCP du projet dans `.gemini/settings.json` (ou
   vérifier ceux déjà versionnés) ; `/mcp` pour l'état.
6. Test final : « déroule le rituel de démarrage » → l'agent lit
   `SESSION_STATE.md` en premier.
