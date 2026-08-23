# IZIDEV avec Codex (OpenAI)

> **Faits vérifiés juillet 2026** — doc officielle
> (developers.openai.com/codex) consultée le 2026-07-05. Ces outils changent
> tous les mois : **re-vérifiez la doc officielle** avant de vous appuyer sur
> un détail, et appliquez la règle de veille
> ([10_VEILLE.md](../../methode/10_VEILLE.md)). La vue d'ensemble multi-outils
> qui fait foi : [08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md).

Codex est l'outil le plus « natif IZIDEV » des quatre grands : il lit
`AGENTS.md` comme format principal et `.agents/skills/` sans configuration.
**Sur un projet IZIDEV, il n'y a rien à installer côté repo** — le kit est lu
tel quel (le shim `CLAUDE.md` est simplement ignoré par Codex).

## 1. Instructions : `AGENTS.md` natif

Doc « agents-md » du 2026-07-05 :

- **Niveau global** : `~/.codex/AGENTS.override.md`, sinon `~/.codex/AGENTS.md`
  (le premier fichier non vide seulement) — vos préférences personnelles,
  jamais les règles du projet.
- **Niveau projet** : Codex remonte de la racine du repo jusqu'au répertoire
  courant et prend, **dans chaque dossier, au plus un fichier** :
  `AGENTS.override.md` > `AGENTS.md` > noms de fallback (configurables via
  `project_doc_fallback_filenames` dans `~/.codex/config.toml`).
- **Concaténation racine → cwd** : les fichiers les plus proches du répertoire
  courant sont injectés en dernier, donc « gagnent » en cas de contradiction.
  Utile en monorepo : un `AGENTS.md` par sous-projet.
- **Pas de syntaxe d'import documentée** — c'est précisément pourquoi
  l'`AGENTS.md` du kit est du **Markdown pur** sans `@import`, avec des liens
  relatifs « lis ce fichier avant de… »
  ([08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md) §3).
- `AGENTS.override.md` est une extension propriétaire Codex (remplacement
  total du fichier de même niveau) : ne pas l'utiliser dans un projet
  multi-outils.

## 2. Skills : `.agents/skills/` natif

Doc skills du 2026-07-05 — Codex découvre les skills dans :
`$CWD/.agents/skills` (+ dossiers parents + `$REPO_ROOT/.agents/skills`),
`~/.agents/skills` (perso), `/etc/codex/skills` (admin), plus les intégrés.

- Les 8 skills du kit sont donc **lus sans aucune configuration**.
- Invocation : explicite (`/skills` pour lister, `$nom-du-skill`) ou implicite
  (selon la `description` du frontmatter).
- Extension propriétaire optionnelle `agents/openai.yaml` : ne pas l'utiliser
  dans les skills partagés du kit.
- **Les custom prompts `~/.codex/prompts/*.md` sont dépréciés au profit des
  skills** (doc custom-prompts, 2026-07-05) — n'investissez plus dedans.
- Test : `/skills` doit lister les 8 skills IZIDEV du projet.

## 3. Configuration et MCP : `config.toml`

- Config générale : `~/.codex/config.toml` (utilisateur) + **surcharges projet
  versionnables dans `.codex/config.toml`** (certaines clés machine — provider,
  auth, télémétrie — ne sont pas surchargeables au niveau projet).
- **MCP client** : serveurs stdio et HTTP streamable, déclarés en
  `[mcp_servers.<id>]` ou gérés par `codex mcp add | list | get | remove`.
  Les outils MCP en écriture passent par le flux d'approbation. Un `.mcp.json`
  de projet (le format Claude Code) n'est **pas** lu par Codex : l'`AGENTS.md`
  du projet doit documenter la commande `codex mcp add` équivalente
  ([08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md) §3).
- Particularité (doc MCP, 2026-07-05) : Codex peut aussi tourner **comme
  serveur MCP** — le seul des quatre grands dont la doc actuelle le confirme.

## 4. Sous-agents : la revue adversariale en contexte frais

Doc subagents du 2026-07-05 : sous-agents définis par **fichiers TOML** dans
`.codex/agents/` (projet) et `~/.codex/agents/` (perso) — champs `name`,
`description`, `developer_instructions`. Exécution **parallèle** (défaut
`max_threads = 6`), pas de récursion (`max_depth = 1` par défaut),
`/agent` pour naviguer entre threads. Les sous-agents héritent de la politique
sandbox du parent. C'est le support natif de la **revue adversariale en
contexte frais** ([04_QUALITE.md](../../methode/04_QUALITE.md)) et du
parallélisme interne ([03_SESSIONS.md](../../methode/03_SESSIONS.md)).

## 5. Restriction à connaître : les questions structurées

L'outil `request_user_input` (questions à choix contraints) est **réservé au
Plan mode** — indisponible dans le mode « code » par défaut (constaté via les
issues du repo officiel openai/codex nº 10384, 12694 et 15293, ouvertes au
2026-07-05 ; pas de page de doc officielle dédiée trouvée à cette date).

Conséquence IZIDEV : pour les **arbitrages groupés du PO**
([07_ROLES_GOUVERNANCE.md](../../methode/07_ROLES_GOUVERNANCE.md)), soit
passer la session en Plan mode le temps de l'arbitrage, soit poser les
questions **en liste numérotée dans le chat, chacune avec sa recommandation** —
le protocole ne change pas, seul le canal change.

## 6. Permissions, sandbox, headless

- **Sandbox** : `read-only` / `workspace-write` (défaut) /
  `danger-full-access`, croisé avec la politique d'approbation `untrusted` /
  `on-request` / `never` (Seatbelt sur macOS, bubblewrap sur Linux/WSL2,
  Windows Sandbox). Préset local sûr :
  `--sandbox workspace-write --ask-for-approval on-request`.
- **Hooks** : `hooks.json` (`~/.codex/hooks.json` ou `.codex/hooks.json`
  projet) ou tables `[hooks]` de `config.toml` — une dizaine d'événements,
  décisions allow/deny, réécriture d'entrée. Sécurité : **trust review
  obligatoire** — Codex fait relire et approuver la définition exacte de tout
  hook projet.
- **Headless / CI** : `codex exec` (sortie JSONL avec `--json`,
  `codex exec resume`), et l'action officielle **`openai/codex-action@v1`**
  (2026-07-05).
- **Parallélisme** : worktrees **automatiques dans l'app Codex** (desktop) ;
  en CLI, worktrees git manuels — voir
  [06_PARALLELISME.md](../../methode/06_PARALLELISME.md) pour le protocole.

## 7. Checklist d'installation sur un projet IZIDEV

1. Cloner le projet, lancer `codex` à la racine.
2. Vérifier que la constitution est lue : « quel est le rituel de démarrage de
   ce projet ? » → la réponse commence par `SESSION_STATE.md`.
3. `/skills` → les 8 skills IZIDEV listés ; invoquer `$demarrer-session`.
4. Déclarer les serveurs MCP du projet (`codex mcp add …`, selon l'`AGENTS.md`
   du projet).
5. Approuver le répertoire `.codex/` du projet si des hooks ou une config
   projet existent (trust review).
