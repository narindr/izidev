---
name: revue-adversariale
description: À invoquer avant le merge de tout diff non trivial (nouvelle surface, écriture de données, sécurité ou accès, migration, diff structurant) — revue multi-lentilles par relecteurs en contexte frais, triage des findings, rapport structuré dans la PR.
---

# Revue adversariale

Un rédacteur ne voit pas ses propres angles morts, et un relecteur qui hérite
de son contexte hérite de ses biais. D'où les trois conditions : **contexte
frais**, **autre regard si possible**, et **« adversarial dans la recherche,
honnête dans le verdict »**.

## 0. Entrées

Le diff complet (la PR), la spec gelée et sa checklist d'acceptation, les
lentilles propres au projet si le cadrage en définit (`docs/cadrage/`).

## 1. Choisir 3 à 5 lentilles selon la nature du diff

**correctness** (logique, régressions) · **sécurité** (injection,
autorisation, secrets) · **performance** (requêtes N+1, volumes réels) ·
**UX/états** (états atteignables, chemins d'erreur) · **rigueur des tests**
(les tests prouvent-ils, ou décorent-ils ?) — plus les lentilles projet
(i18n, accessibilité, migrations…).

## 2. Lancer trois chasseurs en CONTEXTE FRAIS

Des sous-agents à **contexte isolé** — les quatre grands outils (Claude Code,
Codex, Gemini CLI, Cursor) en disposent nativement en juillet 2026. Chaque
chasseur reçoit UNIQUEMENT : le diff, la spec, sa mission — **rien** du
contexte de la session qui a écrit le code.

1. **Le chasseur libre** — passe adversariale générale sur le diff, guidée
   par les lentilles : ce qui est faux, fragile, incohérent avec le code
   environnant.
2. **Le chasseur de cas limites** — les conditions qui cassent. Chaque
   finding structuré : `fichier:ligne`, condition de déclenchement,
   conséquence concrète, garde proposée.
3. **L'auditeur d'acceptation** — le diff contre la checklist gelée : chaque
   case cochée a-t-elle sa preuve ? le périmètre est-il respecté ? un interdit
   franchi ? un écart spec/code non déclaré ?

Posture imposée aux trois : **refute-by-default** — toute affirmation de la
PR (« testé », « couvert », « aucun impact ») est présumée non prouvée jusqu'à
vérification. Mais **AUCUN minimum de findings** : un « rien à signaler »
argumenté est un verdict valide — un minimum imposé ne produit que des
boucles de broutilles.

Encore mieux : faire tourner les chasseurs dans un **autre outil ou modèle**
que celui qui a rédigé — écrit par l'un, relu par l'autre.

## 3. Trier (la session commanditaire, au retour des chasseurs)

1. **Normaliser et dédupliquer** les findings.
2. **Lire le code réel avant de noter.** Interdiction de qualifier un finding
   depuis le seul extrait de diff : ouvrir le fichier réel, le site d'appel
   réel. Beaucoup de findings meurent ici — c'est le but.
3. **Sévérité par conséquence réelle**, réattribuée par le trieur : la
   sévérité annoncée par un chasseur est une indication, pas un verdict
   (l'asymétrie est voulue — le chasseur n'a pas tout le contexte).
4. **Router en quatre paniers** :
   - **décision** — dépasse le périmètre ou l'autorité de la session →
     question au PO, consignée (`docs/PENDING_PO.md`) ;
   - **patch** — corrigé dans le diff et **re-prouvé** par exécution, comme
     n'importe quel code ;
   - **report** — réel mais hors périmètre → consigné `fichier:ligne`, routé
     vers un chantier futur ;
   - **rejet** — faux positif → écarté **explicitement, avec motif**, jamais
     silencieusement.

## 4. Le rapport — obligatoire

Dans la PR (ou le `C-XX.md`) : lentilles passées, findings par panier,
patchs re-prouvés, rejets motivés. **Une revue sans rapport n'a pas eu lieu.**

Pour les tests qui gardent un invariant critique, la lentille « rigueur des
tests » peut exiger la **preuve par mutation** : introduire le défaut que le
test doit attraper, vérifier qu'il échoue, restaurer, consigner.

Référence normative : `methode/04_QUALITE.md` §3-§4 du repo izidev (protocole
adapté de la méthode BMAD, sans minimum de findings).

## Dégradation gracieuse

Sans sous-agents : générer **un fichier de prompt par chasseur** (mission +
diff + spec), à coller dans des sessions séparées — idéalement dans un autre
outil. Sans accès aux outils du tout : produire ces trois prompts directement
dans le chat, à copier-coller, puis trier les retours selon §3.
