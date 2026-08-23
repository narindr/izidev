# IZIDEV avec Claude Code

> **Faits vérifiés juillet 2026** — doc officielle Anthropic
> (code.claude.com/docs) consultée le 2026-07-05. Ces outils changent tous les
> mois : **re-vérifiez la doc officielle** avant de vous appuyer sur un détail,
> et appliquez la règle de veille
> ([10_VEILLE.md](../../methode/10_VEILLE.md)). La vue d'ensemble multi-outils
> qui fait foi : [08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md).

## 1. Instructions : `CLAUDE.md` et l'import `@AGENTS.md`

Claude Code est **l'exception de l'écosystème** : il lit `CLAUDE.md`, **pas**
`AGENTS.md` (« Claude Code reads `CLAUDE.md`, not `AGENTS.md` » — doc
Anthropic, page mémoire, 2026-07-05). Le kit IZIDEV fournit donc un shim
[template/CLAUDE.md](../../template/CLAUDE.md) dont la première ligne,
`@AGENTS.md`, importe la constitution — la méthode recommandée par Anthropic
elle-même (l'alternative symlink casse sous Windows sans droits admin ou
Developer Mode).

Ce qu'il faut savoir (doc du 2026-07-05) :

- **Imports** : syntaxe `@chemin/vers/fichier` (relative au fichier qui
  l'écrit), récursive avec **profondeur max 4**, ignorée dans les blocs de
  code ; les imports hors projet déclenchent un dialogue d'approbation.
- **Hiérarchie de chargement** (du plus large au plus précis) : politique
  managée d'organisation → `~/.claude/CLAUDE.md` (perso) → `./CLAUDE.md` du
  projet → `CLAUDE.local.md` (perso, gitignoré). Les `CLAUDE.md` de
  sous-répertoires sont chargés **à la demande** quand Claude lit ces dossiers.
- **Règles modulaires** : `.claude/rules/*.md`, frontmatter optionnel `paths:`
  (globs) pour des règles path-scopées ; les symlinks y sont supportés.
- **Budget** : conseil officiel < 200 lignes pour le fichier racine — la
  limite du [template/AGENTS.md](../../template/AGENTS.md) n'est pas un hasard.
- `/memory` liste les fichiers effectivement chargés — **LE** test après
  installation. `/init` lancé dans un repo qui a déjà un `AGENTS.md` le lit et
  l'incorpore — inutile sur un projet IZIDEV, le shim est déjà là.

Règle IZIDEV : **zéro règle propre dans `CLAUDE.md`** — un wrapper qui
contredit sa source est en faute
([02_ARTEFACTS.md](../../methode/02_ARTEFACTS.md)).

## 2. Skills : `.claude/skills/` et les symlinks

Claude Code lit `.claude/skills/<nom>/SKILL.md` (projet) et
`~/.claude/skills/` (perso) ; il **ne lit pas** `.agents/skills/`, le
répertoire neutre du standard. Mais il **suit les symlinks** (doc skills,
2026-07-05) — d'où le montage du kit : les 8 skills vivent dans
`.agents/skills/` et `.claude/skills/` ne contient que des liens
(vérification : [DEMARRER_UN_PROJET.md](../DEMARRER_UN_PROJET.md), étape 3).

- Les anciennes `.claude/commands/` sont **fusionnées dans les skills**
  (`.claude/commands/deploy.md` ≡ `.claude/skills/deploy/SKILL.md` → `/deploy`).
- Claude Code offre des extensions propriétaires de skill (`allowed-tools`,
  contrôle d'invocation, exécution en sous-agent) : **ne pas les utiliser dans
  les skills partagés du kit** — seuls `name` et `description` sont portables
  ([08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md)).
- Test : demandez à l'agent d'invoquer `demarrer-session` — il doit dérouler
  le rituel.

## 3. MCP : `.mcp.json`

`claude mcp add` accepte **trois scopes** : `local` (défaut, hors repo),
`project` (**`.mcp.json`** à la racine, versionnable) et `user`. Le scope
projet est celui que recommande la méthode : les serveurs voyagent avec le
repo ([08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md) §3), et
chaque collaborateur les **approuve** à la première utilisation
(`claude mcp reset-project-choices` pour rejouer le choix). Transports :
stdio, SSE, HTTP, WebSocket. Les outils MCP en écriture restent soumis aux
règles de permission et aux hooks (doc MCP, 2026-07-05).

## 4. Sous-agents : la revue adversariale en contexte frais

`.claude/agents/*.md` (Markdown + frontmatter YAML) définit des sous-agents à
**fenêtre de contexte propre**, prompt système dédié, outils restreints ;
délégation automatique selon la `description`, gestion par `/agents`. C'est le
support natif de deux pratiques IZIDEV : la **revue adversariale en contexte
frais** ([04_QUALITE.md](../../methode/04_QUALITE.md)) et le **parallélisme
interne d'une session** ([03_SESSIONS.md](../../methode/03_SESSIONS.md) — ne
pas sur-découper en sessions). Au-delà : *background agents* (sessions
indépendantes monitorées) et *agent teams* (sessions communicantes), documentés
au 2026-07-05.

## 5. Questions structurées, hooks, permissions

- **`AskUserQuestion`** (depuis v2.0.21) : questions à choix multiples en mode
  normal — multi-sélection, option « Other » en texte libre. Le canal idéal
  pour les **arbitrages groupés du PO**
  ([07_ROLES_GOUVERNANCE.md](../../methode/07_ROLES_GOUVERNANCE.md)) ; le
  projet pilote a consigné des dizaines de décisions obtenues ainsi.
- **Hooks** : le système le plus riche des quatre grands outils (~30
  événements, 5 types de handlers — commande shell, HTTP, outil MCP, prompt,
  agent vérificateur), configurés dans `.claude/settings.json` (2026-07-05).
- **Permissions et sandbox** : règles de permission par outil + sandbox Bash
  au niveau OS (Seatbelt sur macOS, bubblewrap sur Linux/WSL2 — pas de Windows
  natif), avec proxy réseau à liste d'autorisation et masquage de credentials.

## 6. Headless, CI, worktrees

- `claude -p "<prompt>"` avec `--output-format text|json|stream-json` (+
  `--json-schema`) ; `--bare` recommandé en CI (ignore hooks/MCP/CLAUDE.md
  locaux). Intégrations officielles **GitHub Actions** et **GitLab CI/CD**
  (2026-07-05).
- **Worktrees git** documentés nativement (hooks `WorktreeCreate`/
  `WorktreeRemove`) — utile pour plusieurs chantiers sur une même machine
  ([06_PARALLELISME.md](../../methode/06_PARALLELISME.md)).

## 7. CLI et web

Au-delà de la CLI, le projet pilote a conduit l'essentiel de ses chantiers en
**sessions Claude Code lancées depuis le navigateur** (retour d'expérience du
pilote — la disponibilité de ce mode selon l'offre est à vérifier sur la doc
officielle). L'environnement web y impose son propre préfixe de branche — la
convention de nommage du kit l'anticipe (« certains outils imposent leur
propre préfixe de branche — l'ID reste obligatoire »,
[template/docs/CHANTIERS.md](../../template/docs/CHANTIERS.md) §4).

## 8. Checklist d'installation sur un projet IZIDEV

1. Cloner le projet, lancer `claude` à la racine.
2. `/memory` → `CLAUDE.md` chargé **et** `AGENTS.md` visible via l'import.
3. Invoquer le skill `demarrer-session` → le rituel se déroule.
4. Si le projet a un `.mcp.json` : approuver ses serveurs à la première
   demande.
5. Test final : « déroule le rituel de démarrage » → l'agent lit
   `SESSION_STATE.md` en premier.

## À surveiller

Le **support natif d'`AGENTS.md`** par Claude Code : demandes communautaires
massives ouvertes (issues anthropics/claude-code nº 6235 et nº 34235,
constatées le 2026-07-05), aucune annonce officielle à cette date. S'il
arrive, le shim `CLAUDE.md` devient supprimable — c'est tracé dans
[08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md) §7.
