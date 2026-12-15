# Posture et gestion de classe

Boîte à outils sur la posture enseignante et la gestion de classe au secondaire I, préparée pour le **groupe de travail (GT) « Gestion de classe »** d'un Cycle d'orientation (CO, 9e–11e HarmoS, Valais). Le sous-groupe « posture de leader » y traite le leadership **en classe** (face aux élèves), pas auprès des collègues.

Le site tient dans `index.html` (HTML, CSS et JS sans framework ni étape de build), plus les PDF des outils dans `outils/`, découpés dans le dossier des pistes (version du 14.12.2026). Il présente des fiches courtes (postures, gestes professionnels, protocoles, formulations, différenciation, repères pour comprendre les élèves), des raccourcis par situation, une section **Références** en APA 7 et une section **Veille**.

## Où vit le site

- **En ligne** : https://7nel.github.io/siteGC/ (GitHub Pages, mis à jour à chaque push sur `main`).
- **Source** : le dépôt GitHub `7nel/siteGC`, et sa copie de travail dans `~/Sites/siteGC`.
- **Veille mensuelle** : une tâche planifiée ajoute le 1er de chaque mois une fiche `veille` dans le dépôt (commit sur `main`). Faire `git pull` avant de travailler en local.
- **Artifact Claude** « Posture et gestion de classe » (https://claude.ai/artifact/45oXbwUZogK1dpAoaN1thE) : copie secondaire, republiée depuis le dépôt sur demande.

## Voir le site en local

```sh
open index.html
```

## Publier une modification

1. `git pull` (récupérer la dernière veille).
2. Modifier, vérifier avec `open index.html`, committer.
3. `git push` : GitHub Pages republie le site en une ou deux minutes.

## Points ouverts

- Licence et mention des auteur·e·s : à définir (travail du GT).
- Police chargée depuis Google Fonts : écart à la charte commune des sites (voir `CLAUDE.md`).
- Références : quelques entrées incomplètes ou non vérifiées (voir `CLAUDE.md`).
