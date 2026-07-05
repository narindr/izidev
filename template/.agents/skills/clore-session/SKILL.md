---
name: clore-session
description: À invoquer à la fin de toute session — objectif atteint, blocage ou saturation de contexte imminente. Met à jour les artefacts selon le rôle, committe et pousse, puis colle le prompt de reprise auto-suffisant dans le chat (livrable de clôture obligatoire, même sur blocage).
---

# Clore une session

Une session bien close est remplaçable : la suivante reprend sans archéologie.
La saturation de contexte est le fonctionnement **nominal**, pas un échec —
elle se traite par cette même clôture, faite tôt (aux premiers signes :
réponses qui oublient le début, relectures répétées).

## 1. Mettre à jour les artefacts de son rôle

| Rôle | Met à jour | N'écrit JAMAIS dans |
|---|---|---|
| **Chantier** | SON `docs/chantiers/C-XX.md` (état, preuves, résiduels consignés, prompt de reprise) + SA ligne du board `docs/CHANTIERS.md` | `SESSION_STATE.md`, `JOURNAL.md`, `GO_LIVE.md` (domaine ORCH, règle R-4) |
| **ORCH** | `SESSION_STATE.md` (nouveau bloc daté en tête), `JOURNAL.md`, `GO_LIVE.md`, board consolidé | le code |
| **Autre** (étude, recette, travail séquentiel) | `SESSION_STATE.md` (bloc daté en tête) + 1 entrée `JOURNAL.md` (1-3 lignes, `[méta]` si incident de process) | — |

Rotation de `SESSION_STATE.md` : garder le bloc courant + les 5 derniers ;
archiver le surplus dans `docs/archive/` (fichier mensuel).

## 2. Commit + push — la PR reflète l'état exact

1. Committer et pousser TOUT (jamais de push direct sur `main`).
2. Travail fini, PR verte et relue, rien d'irréversible en jeu → passer la PR
   `draft → ready → merge` soi-même avant de clore (ne pas attendre pour rien).
3. Travail inachevé ou bloqué → la PR **reste en draft**, fidèle à l'état.
4. Vérifier qu'aucune validation ou décision donnée dans le chat n'est restée
   hors du repo : re-consigner (décision datée, retour daté) — ce qui n'est
   pas dans le repo n'existe pas.

## 3. Le prompt de reprise — livrable obligatoire

**À coller DANS LE CHAT, même si la session se termine sur un blocage** (règle
posée par le PO du projet pilote dès la première semaine). Il vit à DEUX
endroits : dans le fichier d'état (`C-XX.md` ou `SESSION_STATE.md`) ET dans le
chat, car c'est depuis le chat que la session suivante est lancée.

Structure imposée — auto-suffisant : une session neuve qui ne sait RIEN doit
pouvoir reprendre en le collant tel quel :

```
# {{TRIGRAMME}} · <RÔLE-ID>.(n+1) · <libellé>      ← titre de la future session
LIRE D'ABORD : <fichiers exacts, avec leurs §>
CONTEXTE : <projet, chantier, où on en est — 3 lignes max>
ÉTAT EXACT : <branche, PR et son statut, dernier commit,
             checklist §X.Y cochées / restantes, blocage éventuel>
PROCHAINE ACTION : <la première tâche concrète, vérifiable>
GARDE-FOUS : <interdits, périmètre exclusif, jetons applicables>
À LA FIN : mettre à jour <C-XX.md / SESSION_STATE.md>
           + recoller ce prompt dans le chat.
```

Sur blocage, `PROCHAINE ACTION` désigne le déblocage : quoi, par qui (PO ?
outillage ? autre chantier ?), et ce qui peut avancer en attendant.

## 4. Vérification finale (30 secondes)

- [ ] artefacts du rôle à jour, committés, poussés ;
- [ ] statut de la PR fidèle (mergée, ready ou draft — jamais mensonger) ;
- [ ] validations du chat re-consignées dans le repo ;
- [ ] prompt de reprise collé dans le chat ;
- [ ] branches mortes de la session signalées (ou supprimées si l'outillage
      le permet).

Référence normative : `methode/03_SESSIONS.md` du repo izidev.

## Dégradation gracieuse

Sans accès aux outils (pas de commit possible, pas d'écriture de fichiers),
produire dans le chat les documents à copier-coller : le contenu exact des
mises à jour d'artefacts (§1) bloc par bloc avec leur fichier de destination,
puis le prompt de reprise (§3) — un humain les committe.
