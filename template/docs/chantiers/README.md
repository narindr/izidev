# docs/chantiers/ — l'état vivant de chaque chantier

1. **Un fichier par chantier** : `C-XX.md`, créé **au claim** — jamais avant —
   à partir de [TEMPLATE_CHANTIER.md](TEMPLATE_CHANTIER.md).
2. Mis à jour **à chaque push**, prompt de reprise compris : c'est
   **l'assurance-vie du chantier** — une session qui meurt (saturation, crash,
   fin de journée) n'emporte rien, la suivante reprend en `C-XX.(n+1)`.
3. Une session de chantier n'écrit QUE dans son `C-XX.md` et sur SA ligne du
   [board](../CHANTIERS.md) — règle R-4 : les fichiers d'état globaux sont le
   domaine de l'ORCH.
4. `prompts/` contient les textes exacts à coller dans une session neuve :
   [ORCHESTRATEUR.md](prompts/ORCHESTRATEUR.md) (permanent) et un prompt par
   chantier, préparé par l'ORCH depuis le
   [modèle](prompts/TEMPLATE_PROMPT_CHANTIER.md).
