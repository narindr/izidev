> ⚠️ MODÈLE — copiez ce fichier en `docs/runbooks/RUNBOOK_<composant>.md` pour
> CHAQUE composant critique, **avant** son premier déploiement — écrit « à
> froid », jamais pendant l'incident. **Un composant en production sans runbook
> n'est pas fini.** Pour un geste irréversible (déploiement prod, migration de
> données, purge), le runbook est un **document de compréhension — zéro
> exécution** : il se déroule phase par phase, chaque étape à GO requis
> confirmée par {{PO}} (ou son délégataire écrit).

# RUNBOOK — <composant>

## §1 — Le composant

- **Rôle** (2 lignes) : ce qu'il fait, pour qui, et ce qui casse pour les
  utilisateurs s'il tombe.
- **Où** : <environnement, URL / console, dossier du code, spec d'origine>.

## §2 — Symptômes connus

Le point d'entrée de la personne d'astreinte — qui n'a PAS construit le
composant et doit pouvoir agir dès le premier jour :

| Symptôme observable | Cause probable | Aller au geste |
|---|---|---|
| <ex. les utilisateurs ne reçoivent plus les e-mails> | <quota du service d'envoi atteint / clé expirée> | §4.2 |
| <…> | | |

## §3 — Diagnostic : logs et métriques (et ce qu'ils SIGNIFIENT)

Un log qu'on ne sait pas interpréter ne sert à rien — chaque signal porte sa
signification concrète :

| Signal | Où le lire (commande, console) | Signification / seuil d'alerte |
|---|---|---|
| <ex. `rate_limit_exceeded` dans les logs du service X> | <…> | <le fournisseur throttle : les envois partent en retard, pas perdus — agir si > 10/min> |
| <…> | | |

## §4 — Gestes

Chaque geste est **typé** : Acteur (agent / humain / service externe) ·
**GO requis ?** (oui = irréversible → GO explicite tracé) · **Réversible ?** ·
**Vérification** (comment prouver que le geste a marché).

| # | Geste | Acteur | GO requis ? | Réversible ? | Vérification |
|---|---|---|---|---|---|
| 4.1 | <ex. relancer le service> | agent | non | oui | <health check vert, log de démarrage> |
| 4.2 | <ex. faire tourner la clé API> | humain (console) | oui | oui | <envoi de test reçu> |
| 4.3 | <…> | | | | |

## §5 — Dépendances & pannes amont

Ce qui peut tomber EN AMONT du composant, et ce que ça produit ici :

| Dépendance | Si elle tombe, le composant… | Geste / conduite à tenir |
|---|---|---|
| <service externe, base, DNS, file de messages> | <comportement dégradé observable> | <mitigation, ou « attendre + informer les utilisateurs via <canal> »> |

## §6 — Contacts & après l'incident

- **Qui prévenir** : {{PO}} <+ canal>, <support du prestataire, autre
  collaborateur au fait du composant>.
- **Après l'incident** (la boucle ne se referme que consignée) : constat →
  mitigation → entrée `[méta]` au [JOURNAL](../JOURNAL.md) le jour même →
  correctif routé en chantier ([../CHANTIERS.md](../CHANTIERS.md)) → leçon dans
  [DECISIONS](../DECISIONS.md) (« Leçons ») si elle vaut règle.
