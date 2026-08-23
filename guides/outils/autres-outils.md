# IZIDEV avec Cursor, Copilot, Windsurf et les autres

> **Faits vérifiés juillet 2026** — docs officielles de chaque outil
> consultées le 2026-07-05 (URL citées section par section). Ces outils
> changent tous les mois : **re-vérifiez la doc officielle** avant de vous
> appuyer sur un détail, et appliquez la règle de veille
> ([10_VEILLE.md](../../methode/10_VEILLE.md)). La vue d'ensemble multi-outils
> qui fait foi : [08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md).

## 1. Cursor

Doc cursor.com/docs, consultée le 2026-07-05.

- **`AGENTS.md` natif**, à la racine **et** dans les sous-répertoires (le plus
  spécifique gagne). Sur un projet IZIDEV : rien à configurer, la constitution
  est lue telle quelle.
- **`.cursor/rules/*.mdc`** reste le mécanisme pour du **scoping fin** :
  frontmatter `description` / `globs` / `alwaysApply`, quatre modes
  d'application ; l'extension `.mdc` est obligatoire (un `.md` y est ignoré).
  N'en créez que si l'`AGENTS.md` racine + nested ne suffit pas. Précédence :
  Team Rules → Project Rules → User Rules.
- **`.cursorrules` (fichier unique racine) est déprécié** — migrez vers
  `AGENTS.md` ou les Project Rules.
- **Skills** : supportés (page dédiée des docs Cursor ; Cursor figure sur le
  showcase agentskills.io, 2026-07-05). Le détail de la découverte —
  notamment la lecture de `.agents/skills/` — n'a pas été vérifié sur la doc
  au 2026-07-05 : testez, et au besoin collez le contenu du skill comme prompt
  (dégradation gracieuse du kit).
- **Sous-agents** : `.cursor/agents/` (Markdown + YAML, depuis Cursor 2.4),
  contexte propre par sous-agent, modes foreground/background, jusqu'à
  **8 en parallèle** — support natif de la revue adversariale en contexte
  frais ([04_QUALITE.md](../../methode/04_QUALITE.md)).
- **Questions structurées** : `AskQuestion` est **réservé au Plan Mode**
  (demandes communautaires ouvertes pour l'étendre — forum Cursor,
  2026-07-05) ; un bug de réponses fabriquées en headless a été rapporté
  (source secondaire). Conséquence IZIDEV : arbitrages groupés via le Plan
  Mode, ou en liste numérotée dans le chat avec recommandations.
- **Hooks** : `.cursor/hooks.json` (~20 événements), avec **compatibilité
  annoncée des hooks Claude Code** ; policies enterprise non affaiblissables.
- **MCP** : `.cursor/mcp.json` (projet) + `~/.cursor/mcp.json` (global) ;
  stdio, SSE, HTTP ; approbation des outils par défaut.
- **Headless / parallélisme** : `cursor-agent -p` pour la CI (pas d'action
  GitHub officielle identifiée au 2026-07-05) ; worktrees natifs documentés.

## 2. GitHub Copilot et VS Code

Docs docs.github.com et code.visualstudio.com, consultées le 2026-07-05.

- **`AGENTS.md` natif, « nearest wins »** : lu n'importe où dans le repo, le
  plus proche du fichier travaillé gagne. Copilot accepte aussi `CLAUDE.md` ou
  `GEMINI.md` à la racine comme alternatives.
- Mécanismes propres, à ne pas utiliser pour dupliquer la constitution :
  `.github/copilot-instructions.md` (repo-wide) et
  `.github/instructions/*.instructions.md` (path-scopé par frontmatter
  `applyTo:`) — réservez-les au scoping fin de la revue de code Copilot.
- **Côté VS Code** : settings `chat.useAgentsMdFile` (activé par défaut),
  `chat.useNestedAgentsMdFiles` (expérimental) — et, remarquable,
  `chat.useClaudeMdFile` : l'écosystème Microsoft lit désormais aussi les
  fichiers Claude.
- **Skills** : Agent Skills supportés (pages officielles listées sur le
  showcase agentskills.io ; détail des emplacements non vérifié au
  2026-07-05) — même conseil que pour Cursor : testez, sinon collez.
- Précédence des instructions : personnelles > repo > organisation ;
  les instructions repo-wide et path-scopées se cumulent.

## 3. Windsurf / Devin (Cognition)

Doc docs.windsurf.com (intégrée aux Devin Docs), consultée le 2026-07-05.

- **`AGENTS.md` natif** : auto-découvert et injecté dans le moteur de Rules
  (`.devin/rules/`, legacy `.windsurf/rules/`). À la racine = règle always-on ;
  dans un sous-dossier = règle glob auto-générée `<dossier>/**`.
- Markdown pur, pas de frontmatter requis. La doc résume : `AGENTS.md` pour
  des instructions simples par emplacement, les Rules pour plus de contrôle.
- **Skills** : Windsurf n'apparaît **pas** sur le showcase agentskills.io au
  2026-07-05 — considérez les skills comme non supportés et utilisez le
  copier-coller (dégradation gracieuse).

## 4. Zed, Warp, Jules, Aider, JetBrains Junie…

Tous listés comme supportant `AGENTS.md` sur agents.md (consulté le
2026-07-05) — **support non vérifié individuellement sur leurs docs**. Le
test est simple et vaut pour n'importe quel outil : demandez « quel est le
rituel de démarrage de ce projet ? » ; si la réponse commence par
`SESSION_STATE.md`, la constitution est lue.

## 5. Tableau de compatibilité (récapitulatif, juillet 2026)

| Outil | `AGENTS.md` | Scoping fin natif | Skills | MCP (config projet) | Restriction notable |
|---|---|---|---|---|---|
| **Cursor** | ✅ racine + nested | `.cursor/rules/*.mdc` (globs) | ✅ (détail non vérifié) | `.cursor/mcp.json` | questions structurées en Plan Mode seulement |
| **Copilot (GitHub.com)** | ✅ nearest-wins | `.github/instructions/*.instructions.md` (`applyTo`) | ✅ (détail non vérifié) | — | — |
| **VS Code (Copilot)** | ✅ (setting activé) | `applyTo` | ✅ (détail non vérifié) | `.vscode/mcp.json` (source secondaire) | nested expérimental |
| **Windsurf / Devin** | ✅ racine + nested→glob | `.devin/rules/` (globs) | ❌ (absent du showcase) | non vérifié | — |
| **Zed, Warp, Jules, Aider…** | listés sur agents.md | — | — | — | non vérifié individuellement |

Pour Codex, Gemini CLI et Claude Code : leurs guides dédiés
([codex.md](codex.md), [gemini-cli.md](gemini-cli.md),
[claude-code.md](claude-code.md)).

## 6. Votre outil n'y est pas ?

Aucune importance : **les artefacts IZIDEV sont du Markdown standard**, sans
syntaxe propriétaire — c'est un choix de conception
([08_MULTI_OUTILS_IA.md](../../methode/08_MULTI_OUTILS_IA.md) §3). Dans
n'importe quel agent ou simple chat web :

1. collez le contenu de l'`AGENTS.md` du projet en début de conversation
   (ou indiquez son chemin si l'outil lit des fichiers) ;
2. collez le contenu du skill voulu
   (ex. [demarrer-session](../../template/.agents/skills/demarrer-session/SKILL.md))
   comme prompt — chaque skill du kit est autoportant et se termine par sa
   consigne de dégradation gracieuse ;
3. les rituels qui exigent des outils (commits, PR) se dégradent en
   « documents à copier-coller » qu'un humain exécute.

La méthode ne dépend d'aucune capacité propriétaire — seulement de fichiers
lus et écrits dans le repo.
