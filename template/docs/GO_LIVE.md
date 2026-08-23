> ⚠️ TEMPLATE — définissez VOS paliers en session de cadrage (la gradation
> ci-dessous est un exemple éprouvé, à adapter et à réduire au besoin),
> remplacez les `{{…}}`, puis supprimez ce bandeau.

# GO_LIVE — la distance au fonctionnel de {{PROJET}}

> **La vue maîtresse : répondre en 30 secondes à « où en est-on ? ».** Règles :
> 1. En mode parallèle, **domaine exclusif de l'ORCH** (règle R-4,
>    [CHANTIERS.md](CHANTIERS.md)) ; mis à jour à chaque session ORCH.
> 2. Tout compte-rendu d'ORCH **commence** par les trois données du §2.
> 3. **Une bascule de palier = un GO explicite de {{PO}}**, tracé au §3 —
>    jamais une auto-déclaration de session.

## §1 — Les paliers

| # | Palier | État | Ce qui manque / qui bloque |
|---|---|---|---|
| P1 | Construit et déployé sur l'environnement de validation | ☐ | |
| P2 | Validé écran par écran avec {{PO}} | ☐ | |
| P3 | Fonctionnel pour les utilisateurs internes | ☐ | |
| P4 | Retours d'usage intégrés et re-prouvés | ☐ | |
| P5 | Durcissement pré-ouverture (checklist sécurité passée, runbooks écrits) | ☐ | |
| P6 | Ouvert aux premiers utilisateurs réels | ☐ | |
| P7 | GO-LIVE production | ☐ | |

Chaque bascule de palier suppose une recette (`docs/RECETTE_<date>.md`) dont le
verdict appartient à {{PO}}. Toute ouverture à de vrais utilisateurs (P6, P7)
suppose le durcissement franchi — checklist de
[cadrage/04_SECURITE_ACCES.md](cadrage/04_SECURITE_ACCES.md) §5 prouvée et
runbooks écrits ([modèle](runbooks/TEMPLATE_RUNBOOK.md)) : c'est l'objet de P5,
jamais un rattrapage d'après-coup.

## §2 — Distance au fonctionnel (à tenir à jour)

- **Palier courant** : <Px>
- **Bloqueur n°1** : <LE truc qui empêche la prochaine bascule — un seul, nommé>
- **Prochaine bascule** : <Px → Py : ce qui la déclenche>

Phrase-type de tout compte-rendu : **« On est au palier Px · bloqueur n°1 : Y ·
prochaine bascule : Z. »**

## §3 — Historique des bascules (append-only)

| Date | Bascule | GO donné par | Trace (décision, PR, rapport) |
|---|---|---|---|
| | | | |
