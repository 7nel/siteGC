# Posture et gestion de classe

Boîte à outils sur la posture enseignante et la gestion de classe au secondaire I, préparée pour le **groupe de travail (GT) « Gestion de classe »** d'un Cycle d'orientation (CO, 9e–11e HarmoS, Valais). Le sous-groupe « posture de leader » y traite le leadership **en classe** (face aux élèves), pas auprès des collègues.

Le site tient dans `index.html` (HTML, CSS et JS sans framework ni étape de build), plus les PDF des outils dans `outils/`, découpés dans le dossier des pistes (version du 14.12.2026). Il présente des fiches courtes (postures, gestes professionnels, protocoles, formulations, différenciation, repères pour comprendre les élèves), des raccourcis par situation, une section **Références** en APA 7 et une section **Veille**.

## Où vit le site

Il existe aujourd'hui **deux copies** qui peuvent diverger :

| Copie | Rôle | Qui la modifie |
|---|---|---|
| Artifact Claude « Posture et gestion de classe » (https://claude.ai/artifact/45oXbwUZogK1dpAoaN1thE) | Version publiée, partagée avec le GT | Claude (projet « GT gestion de classe ») et la tâche de veille mensuelle |
| Ce dossier (`~/Sites/siteGC`), dépôt GitHub `7nel/siteGC` | Copie de travail, suivie avec git | Pauline, avec Claude Code dans le terminal |

Copie locale faite le 15.12.2026 depuis la version `1797359181-2373` de l'artifact (SHA-256 de `index.html` : `fdccf3218ed1ed032d0b7dc75282f262f4177a0806854ab8e6139e8136f65523`).

**Veille mensuelle.** Une tâche planifiée ajoute le 1er de chaque mois (première fois le 1.1.2027) une fiche `veille` **directement dans l'artifact**, pas dans ce dépôt. Après chaque passage, l'artifact a donc un contenu que la copie locale n'a pas.

## Voir le site en local

```sh
open index.html
```

## Synchroniser les deux copies

- **Artifact → local** (après une veille ou une modification faite dans Claude) : demander à Claude, dans le projet « GT gestion de classe », de recopier l'`index.html` de l'artifact dans ce dossier, puis vérifier la différence avec `git diff` avant de committer.
- **Local → artifact** (republier une modification faite ici) : d'abord récupérer la dernière version de l'artifact et fusionner (sinon les fiches de veille ajoutées entre-temps seraient perdues), puis demander à Claude de republier ce fichier sur l'artifact.

Les deux sens peuvent aussi se faire depuis Claude Code dans ce dossier : l'accès aux outils d'artifacts depuis le terminal a été vérifié le 15.12.2026.

## Mettre sur GitHub

Voir les étapes dans `CLAUDE.md` (section « GitHub »). Rien n'est publié tant que Pauline ne le décide pas.

## Points ouverts

- Licence et mention des auteur·e·s : à définir (travail du GT).
- Dépôt public ou privé, et publication éventuelle sur GitHub Pages : à décider (le site cite des documents du GT).
- Police chargée depuis Google Fonts : écart à la charte commune des sites (voir `CLAUDE.md`).
- Références : quelques entrées incomplètes ou non vérifiées (voir `CLAUDE.md`).
