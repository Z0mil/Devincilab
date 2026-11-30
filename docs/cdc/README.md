# CDC et contexte projet

Déposer ici les documents fournis par l'utilisateur :

- `cdc.md` (ou `.pdf`, `.docx`) : cahier des charges ;
- `contexte.md` : stack imposée, contraintes techniques, maquettes, existant ;
- `annexes/` : captures, schémas, jeux de données, documents métier.

Après réception, l'orchestrateur met à jour `suivi.json` :

- `contexte.cdc.statut` → `recu`
- `contexte.cdc.chemin`, `recu_le`, `resume`
- `contexte.stack`, `contexte.contraintes`

Puis il découpe le CDC en tâches vérifiables (`taches[]`) et met à jour
`reprise.prochaine_etape`.
