# Démarrer un projet — le pas-à-pas d'amorçage

> D'un repo vide à un projet cadré, prêt pour sa première spec. Ce guide couvre
> les phases **AMORÇAGE** et **CADRAGE** du
> [cycle de vie](../methode/01_CYCLE_DE_VIE.md), jusqu'à la première spec gelée.
> Comptez une à deux heures pour les étapes 1 à 3 et 6, plus une session de
> cadrage avec le PO pour les étapes 4 et 5.
>
> **Vous partez d'une simple idée ?** C'est prévu : la session de cadrage
> (étapes 4-5) est justement l'exercice qui la rend concrète — vision, signal
> de succès, paliers, non-objectifs — au prix d'une discussion, zéro code. Si
> l'idée est encore trop floue pour être cadrée, explorez d'abord librement
> (spike jetable : [cycle de vie](../methode/01_CYCLE_DE_VIE.md), M-010) et
> copiez le kit le jour où UNE idée mérite un examen sérieux.

## 0. Prérequis

1. **git** et un compte sur une forge (GitHub ou équivalent) : la méthode
   repose sur les PR et une CI — pas de forge, pas de méthode.
2. **Un agent IA opérationnel**, n'importe lequel — la méthode est la même.
   Configuration par outil : [Claude Code](outils/claude-code.md) ·
   [Codex](outils/codex.md) · [Gemini CLI](outils/gemini-cli.md) ·
   [Cursor, Copilot et les autres](outils/autres-outils.md).
3. **Le PO disponible** pour la session de cadrage (étape 4) : le cadrage est
   un dialogue, pas un formulaire.
4. **Trois noms décidés** : le nom du projet (`{{PROJET}}`), le trigramme de
   nommage des sessions (`{{TRIGRAMME}}`, ex. `PRJ`) et le prénom du PO
   (`{{PO}}`).
5. Optionnel : Node.js, uniquement si vous copiez le kit via `npx degit`.

## 1. Créer le repo et copier le kit

Créez un repo **vide** sur votre forge, puis copiez le contenu de
[template/](../template/AGENTS.md) dedans :

```bash
# Option A — copie depuis un clone d'izidev (préserve les symlinks de skills)
git clone https://github.com/narindr/izidev.git
cp -r izidev/template/. {{PROJET}}/     # le « /. » copie AUSSI les dotfiles

# Option B — degit (sans cloner izidev) : recréez ENSUITE les symlinks (§3) —
# degit les réécrit en chemins absolus vers son cache, supprimé après la copie
# (degit 3.8.0, vérifié par exécution le 2026-08-23)
npx degit narindr/izidev/template {{PROJET}}
```

⚠️ **Les dotfiles comptent.** `cp -r template/* dest/` les perdrait. Vérifiez
qu'ils sont bien arrivés :

```bash
cd {{PROJET}}
ls -la          # attendus : .agents/  .claude/  .github/  .gitignore
```

Puis initialisez et poussez :

```bash
git init -b main
git add -A && git commit -m "Amorçage IZIDEV : copie du kit template"
git remote add origin <url-du-repo> && git push -u origin main
```

Ce premier commit est le **seul** autorisé directement sur `main` : il fait
passer le repo de vide à amorcé. Activez ensuite la **protection de branche**
sur `main` dans votre forge (PR obligatoire) — tout le reste passe par des PR
draft d'abord ([05_GIT_PR.md](../methode/05_GIT_PR.md)).

## 2. Remplir les placeholders

Le kit utilise six placeholders. Trois se remplissent **maintenant**, trois
peuvent attendre la session de cadrage s'ils ne sont pas encore connus :

| Placeholder | Signification | Quand |
|---|---|---|
| `{{PROJET}}` | nom du repo / du produit | maintenant |
| `{{TRIGRAMME}}` | préfixe de nommage des sessions (ex. `PRJ`) | maintenant |
| `{{PO}}` | prénom du product owner | maintenant |
| `{{STACK}}` | résumé de la stack | au cadrage (`01_STACK.md`) |
| `{{ENV_DEV}}` | l'environnement de dev commun | au cadrage |
| `{{RESSOURCES_EXCLUSIVES}}` | les ressources partagées qui deviendront des jetons | au cadrage |

Remplacement global des trois premiers (les skills étant des symlinks non
traversés par `grep -r`, chaque fichier n'est édité qu'une fois, dans
`.agents/skills/`) :

```bash
grep -rl '{{PROJET}}'    . --exclude-dir=.git | xargs sed -i 's/{{PROJET}}/mon-projet/g'
grep -rl '{{TRIGRAMME}}' . --exclude-dir=.git | xargs sed -i 's/{{TRIGRAMME}}/PRJ/g'
grep -rl '{{PO}}'        . --exclude-dir=.git | xargs sed -i 's/{{PO}}/Camille/g'
```

**macOS** (BSD sed) : remplacez `sed -i` par `sed -i ''` dans les trois
commandes.

⚠️ Ne touchez pas aux expressions `${{ … }}` de
`.github/workflows/ci.yml` : c'est de la syntaxe GitHub Actions, pas un
placeholder IZIDEV (les commandes ci-dessus ne les atteignent pas).

**Liste exhaustive, fichier par fichier** — pour un remplissage manuel ou une
vérification :

| Fichier | Placeholders |
|---|---|
| `AGENTS.md` | `{{PROJET}}` · `{{PO}}` · `{{STACK}}` · `{{ENV_DEV}}` · `{{RESSOURCES_EXCLUSIVES}}` |
| `CLAUDE.md` | `{{PO}}` |
| `SESSION_STATE.md` | `{{PROJET}}` · `{{PO}}` |
| `.github/workflows/ci.yml` | `{{STACK}}` (dans le job `gates` commenté) |
| `docs/DECISIONS.md` | `{{PROJET}}` · `{{PO}}` |
| `docs/JOURNAL.md` | `{{PROJET}}` |
| `docs/PENDING_PO.md` | `{{PO}}` |
| `docs/GO_LIVE.md` | `{{PROJET}}` · `{{PO}}` |
| `docs/CHANTIERS.md` | `{{PROJET}}` · `{{TRIGRAMME}}` · `{{PO}}` · `{{ENV_DEV}}` · `{{RESSOURCES_EXCLUSIVES}}` |
| `docs/cadrage/00_PERIMETRE.md` → `05_SLICES.md` | `{{PROJET}}` · `{{PO}}` — plus `{{STACK}}` · `{{ENV_DEV}}` · `{{RESSOURCES_EXCLUSIVES}}` dans `01_STACK.md` |
| `docs/specs/TEMPLATE_SPEC.md` | `{{PO}}` |
| `docs/chantiers/TEMPLATE_CHANTIER.md` | `{{TRIGRAMME}}` |
| `docs/chantiers/prompts/ORCHESTRATEUR.md` | `{{PROJET}}` · `{{TRIGRAMME}}` · `{{PO}}` · `{{ENV_DEV}}` |
| `docs/chantiers/prompts/TEMPLATE_PROMPT_CHANTIER.md` | `{{PROJET}}` · `{{TRIGRAMME}}` · `{{PO}}` |
| `docs/runbooks/TEMPLATE_RUNBOOK.md` | `{{PO}}` |
| `.agents/skills/*/SKILL.md` | `{{PO}}` (cadrer-projet, rediger-spec, recette) · `{{TRIGRAMME}}` (clore-session, orchestrer) |

Contrôle final — il ne doit rester que les placeholders volontairement gardés
pour le cadrage :

```bash
grep -rn --exclude-dir=.git -E '\{\{(PROJET|TRIGRAMME|PO|STACK|ENV_DEV|RESSOURCES_EXCLUSIVES)\}\}' .
```

Les bandeaux `> ⚠️ TEMPLATE …` se suppriment au moment indiqué par chaque
bandeau (la plupart maintenant, certains en fin de cadrage).

Dernier point : les liens `../methode/…` d'`AGENTS.md` pointent vers le repo
izidev — **morts dans votre projet**. Gardez-les comme références
bibliographiques (méthode IZIDEV) ou remplacez-les par l'URL publique du repo
izidev ; les autres documents du kit citent déjà la méthode sans lien.

## 3. Vérifier les skills (symlinks)

Le kit stocke les 8 skills dans `.agents/skills/` (le répertoire portable —
[08_MULTI_OUTILS_IA.md](../methode/08_MULTI_OUTILS_IA.md)) et fournit des
symlinks pour Claude Code :

```bash
ls -l .claude/skills
# attendu : 8 liens du type
#   demarrer-session -> ../../.agents/skills/demarrer-session
```

Si les liens sont arrivés cassés (copie via degit — constaté avec degit 3.8.0
le 2026-08-23 — ou sur un système sans symlinks) ou transformés en fichiers
texte, recréez-les :

```bash
cd .claude/skills
for s in ../../.agents/skills/*/; do
  n=$(basename "$s"); ln -sfn "../../.agents/skills/$n" "$n"
done
cd ../..
```

**Alternative Windows / équipe hétérogène** : sous Windows, créer un symlink
exige des droits administrateur ou le Developer Mode (avertissement de la doc
Anthropic, consultée le 2026-07-05). Remplacez alors les symlinks par une
**copie synchronisée** :

```bash
rm -rf .claude/skills && mkdir -p .claude/skills
cp -r .agents/skills/. .claude/skills/
```

Règle qui va avec : **la source unique reste `.agents/skills/`** — toute
modification d'un skill s'y fait, puis on rejoue la copie (mettez la commande
dans un script `scripts/sync-skills.sh` si l'équipe édite souvent les skills).

Enfin, vérifiez que **votre outil découvre les skills** : le test par outil est
dans chaque guide ([Claude Code](outils/claude-code.md),
[Codex](outils/codex.md), [Gemini CLI](outils/gemini-cli.md)).

**Committez les modifications des étapes 2 et 3 dans une première PR draft**
(`[AMORÇAGE] Placeholders et skills`), comme tout le reste — le push direct de
l'étape 1 était le seul autorisé.

## 4. La session de cadrage

Ouvrez une session avec votre agent, nommée `{{TRIGRAMME}} · CADRAGE ·
<produit>`, **avec le PO présent**, et invoquez le skill
[`cadrer-projet`](../template/.agents/skills/cadrer-projet/SKILL.md) — ou, si
votre outil ne charge pas les skills, **collez son contenu comme prompt** :
chaque skill du kit est autoportant, c'est voulu (dégradation gracieuse,
[08_MULTI_OUTILS_IA.md](../methode/08_MULTI_OUTILS_IA.md)).

La session conduit le cadrage document par document (`00_PERIMETRE` →
`04_SECURITE_ACCES`) : signal de succès (« dans 12 mois… »), paliers
V1.0/V1.1/V1.2, non-objectifs, stack sourcée, ressources exclusives,
sécurité — puis enchaîne le **découpage** (`05_SLICES`, phase 3 du
[cycle de vie](../methode/01_CYCLE_DE_VIE.md)) une fois `00→04` gelés.
Elle produit :

1. `docs/cadrage/00→04` **gelés** (bandeau daté), puis `05_SLICES` rempli et
   **gelé** dans la foulée (découpage) ;
2. les décisions initiales dans `docs/DECISIONS.md`, consignées le jour même ;
3. l'`AGENTS.md` du projet adapté (§1, §2, §6, §7) — y compris les
   placeholders restants de l'étape 2 ;
4. la **table des jetons** de `docs/CHANTIERS.md` (une ligne par ressource
   exclusive identifiée) ;
5. les questions restées ouvertes dans `docs/PENDING_PO.md`.

Règle absolue de la phase : **zéro code applicatif pendant le cadrage**
([01_CYCLE_DE_VIE.md](../methode/01_CYCLE_DE_VIE.md), phase 2). Le tout part
en PR (draft → ready → merge), comme tout le reste.

## 5. Première slice, première spec

Toujours d'après [01_CYCLE_DE_VIE.md](../methode/01_CYCLE_DE_VIE.md) :

1. Prenez la **première slice** de `docs/cadrage/05_SLICES.md` (l'ordre du
   découpage fait foi : producteur de données avant consommateur).
2. Lancez une session avec le skill
   [`rediger-spec`](../template/.agents/skills/rediger-spec/SKILL.md) : elle
   produit une spec auto-suffisante depuis
   [le modèle](../template/docs/specs/TEMPLATE_SPEC.md), pose ses questions au
   PO **avant** le gel, écrit la checklist d'acceptation vérifiable par
   exécution, et s'auto-évalue au gate **PASS / CONCERNS / FAIL**.
3. Gate PASS → la construction peut commencer, **séquentielle d'abord** : les
   premières tranches se construisent une par une ; le parallélisme par
   chantiers attend un socle stable
   ([06_PARALLELISME.md](../methode/06_PARALLELISME.md)).
4. Clôturez chaque session par le rituel (skill
   [`clore-session`](../template/.agents/skills/clore-session/SKILL.md)) :
   `SESSION_STATE.md` reçoit son premier bloc réel, `docs/JOURNAL.md` sa
   première entrée, et le **prompt de reprise est collé dans le chat**.

## 6. Activer la CI

Le fichier [.github/workflows/ci.yml](../template/.github/workflows/ci.yml)
du kit contient deux jobs :

1. **`secrets`** (gitleaks) — **actif dès le premier push**, avant tout code
   applicatif. Sur push et PR, il scanne les commits concernés ; le scan de
   l'historique **complet** se lance à la main (workflow_dispatch, onglet
   Actions) — exigé au plus tard par la checklist de durcissement. Selon la doc
   de `gitleaks/gitleaks-action` (consultée le 2026-08-23), une licence (secret
   `GITLEAKS_LICENSE`) est requise pour les organisations GitHub, pas pour les
   comptes personnels. Vérifiez dans l'onglet Actions que le job passe au vert.
2. **`gates`** — commenté, à adapter **en fin de cadrage** : dé-commentez et
   remplacez les `echo` par les commandes réelles de votre stack (lint,
   typecheck, tests, build), reportées à l'identique dans `AGENTS.md` §7
   (source unique).

Règle gravée en tête du fichier : **on AJOUTE des garde-fous, on n'en retire
jamais** — et le commentaire d'en-tête liste honnêtement ce que la CI ne
vérifie pas encore ([05_GIT_PR.md](../methode/05_GIT_PR.md)).

## 7. Checklist finale — le projet est amorcé quand…

- [ ] Le kit est copié **dotfiles compris** (`.agents/`, `.claude/`,
  `.github/`, `.gitignore` présents) ;
- [ ] la protection de `main` est active — plus aucun push direct possible ;
- [ ] le `grep` des placeholders ne renvoie plus rien, bandeaux
  `⚠️ TEMPLATE` supprimés ;
- [ ] les 8 skills sont découverts par votre outil (symlinks vérifiés, ou
  copie synchronisée en place) ;
- [ ] la CI est verte avec le job `secrets` actif ;
- [ ] `docs/cadrage/00→05` sont remplis et **gelés**, décisions initiales
  consignées, `AGENTS.md` adapté ;
- [ ] la table des jetons de `docs/CHANTIERS.md` est remplie ;
- [ ] `SESSION_STATE.md` porte son premier bloc réel, `docs/JOURNAL.md` sa
  première entrée ;
- [ ] la première spec est **gelée** avec un gate PASS.

Ensuite : construction tranche par tranche
([01_CYCLE_DE_VIE.md](../methode/01_CYCLE_DE_VIE.md), phase 4), et
[ONBOARDING.md](ONBOARDING.md) pour chaque collaborateur qui rejoint le
projet.
