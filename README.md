# MesTrajets — Mises à jour du barème kilométrique

Ce dépôt public héberge le fichier `bareme.json` que l'application MesTrajets
vérifie automatiquement chaque semaine pour ses utilisateurs abonnés à la
**maintenance annuelle**.

## URL de consommation

L'app télécharge le fichier depuis GitHub Pages :

```
https://faycalbennasr39.github.io/mestrajets-updates/bareme.json
```

L'URL raw fonctionne aussi comme fallback :

```
https://raw.githubusercontent.com/faycalbennasr39/mestrajets-updates/main/bareme.json
```

## Structure du fichier

```json
{
  "version": "2026",
  "publishedAt": "2026-01-15",
  "voiture": {
    "seuils": [5000, 20000],
    "rows": [
      { "max": 3, "t1": 0.529, "t2r": 0.316, "t2f": 1065, "t3": 0.370 },
      ...
      { "max": null, "t1": 0.697, "t2r": 0.394, "t2f": 1515, "t3": 0.470 }
    ]
  },
  "moto": {
    "seuils": [3000, 6000],
    "rows": [ ... ]
  }
}
```

- **version** — chaîne libre. L'app compare avec la version qu'elle a déjà.
  Changer cette valeur = déclencher la mise à jour pour tous les utilisateurs
  abonnés à la maintenance à leur prochaine ouverture (max 7 jours).
- **publishedAt** — date de publication (ISO 8601 `YYYY-MM-DD`), affichée dans l'app.
- **seuils** — les 2 bornes des tranches en km cumulés/an.
- **rows[].max** — puissance CV max de cette ligne. `null` = illimité (dernière ligne).
- **rows[].t1** — taux €/km si km ≤ seuils[0].
- **rows[].t2r** — taux €/km si seuils[0] < km ≤ seuils[1].
- **rows[].t2f** — montant fixe ajouté à t2r × km (assure continuité aux bornes).
- **rows[].t3** — taux €/km si km > seuils[1].

## Comment mettre à jour le barème (procédure annuelle)

1. Le barème kilométrique officiel est publié généralement en janvier par
   l'administration fiscale française (BOI-BAREME-000001).
2. Récupérer les nouveaux taux depuis le bulletin officiel.
3. Modifier `bareme.json` :
   - Incrémenter `version` (ex : `"2027"`).
   - Mettre à jour `publishedAt`.
   - Remplacer les valeurs `t1`, `t2r`, `t2f`, `t3` pour chaque ligne.
4. Committer et pusher sur `main` :
   ```
   git add bareme.json
   git commit -m "Bareme 2027"
   git push
   ```
5. GitHub Pages redéploie automatiquement en ~1 minute.
6. Les utilisateurs abonnés à la maintenance verront la mise à jour à leur
   prochaine ouverture d'app (dans les 7 jours suivant le push).

## Sécurité

Ce dépôt ne contient **aucune donnée sensible ni secret** :
- Le barème est une information publique (Bulletin officiel des impôts).
- Aucune donnée personnelle ni identifiant technique.
- L'app télécharge en lecture seule, sans envoyer aucune info.

Le master secret du système de licence, lui, **n'est PAS dans ce dépôt**
(il vit uniquement chez Fayçal dans `Generateur-de-cles/genkey.cjs`).
