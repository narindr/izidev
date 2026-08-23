> ⚠️ TEMPLATE — remplacez les `{{…}}`, remplacez le bloc d'exemple par votre
> premier bloc réel (l'amorçage du projet), puis supprimez ce bandeau.

# SESSION_STATE — {{PROJET}}

> **L'état courant unique.** LE fichier lu en premier à chaque session. Blocs
> datés, le plus récent EN TÊTE. Règles :
> 1. **Borné : bloc courant + les 5 précédents, maximum.** Au-delà, rotation
>    mensuelle vers `docs/archive/SESSION_STATE_AAAA-MM.md`
>    ([docs/archive/](docs/archive/README.md)) — jamais de suppression.
> 2. En mode parallèle, ce fichier est le **domaine exclusif de l'ORCH**
>    (règle R-4, [docs/CHANTIERS.md](docs/CHANTIERS.md)) : une session de
>    chantier écrit dans SON `docs/chantiers/C-XX.md`, pas ici.
> 3. **Le présent et le futur vivent ici ; le passé va au
>    [JOURNAL](docs/JOURNAL.md).** Pas de récit : l'état, les prochaines
>    actions, ce qui attend {{PO}}.

---

> **SESSION AAAA-MM-JJ (<RÔLE-ID>, ex. `ORCH-1` ou `C-02.1`) — <titre dense :
> ce qui a changé, en une ligne>** *(bloc d'exemple — à remplacer)*

- **Fait** : <consolidation par item, preuve à l'appui — ex. C-02 ✅ (PR #14,
  checklist 6/6 par exécution réelle) ; D-012 consignée>.
- **🚀 À lancer** : <les prochaines sessions : titre exact à donner + prompt à
  coller (lien vers `docs/chantiers/prompts/…`)>.
- **Côté {{PO}}** : <actions humaines en attente — détail dans
  [PENDING_PO](docs/PENDING_PO.md)>.
- **Distance au fonctionnel** : palier <Px> · bloqueur n°1 : <…> · prochaine
  bascule : <…> (cohérent avec [GO_LIVE](docs/GO_LIVE.md)).
- **Mission de la prochaine session** : <une ligne — ou le prompt de reprise si
  la session s'est close en saturation>.
