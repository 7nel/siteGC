# Posture et gestion de classe — règles du projet

Ce fichier complète les règles communes de `~/Sites/CLAUDE.md`, qui s'appliquent aussi ici. Les écarts sont déclarés plus bas.

## Contexte

- Site du groupe de travail « Gestion de classe » d'un Cycle d'orientation (CO, 9e–11e HarmoS, Valais). Sous-groupe de Pauline : « posture de leader », au sens du leadership **en classe** (face aux élèves), pas auprès des collègues.
- Public : enseignant·e·s du CO (pas les élèves). Lecture sur ordinateur, tablette et téléphone ; pas de vue projetée.
- Ce n'est pas un outil de la suite PL : pas de préfixe `PL-`.
- Dossier local : `~/Sites/siteGC` (renommé le 15.12.2026, anciennement `PL-GC`). Dépôt GitHub : `7nel/siteGC`, même nom et même casse que le dossier (GitHub Pages distingue majuscules et minuscules).

## Exigences (règles du projet)

- **Rigueur absolue** : c'est un travail professionnel, partagé avec des collègues.
- **Structure claire et organisation lisible** : fiches courtes, liens entre fiches cohérents, pas de doublon.
- **Tout vérifier scrupuleusement** : chaque affirmation, chaque lien interne, chaque référence. Ne jamais inventer une référence, un DOI, une page ou une année ; si ce n'est pas vérifiable, l'écrire.
- **APA 7** pour toutes les références (DOI sous la forme `https://doi.org/...`). Sources à comité de lecture de préférence. Dans la version copiée le 15.12.2026, les références sont des chaînes simples dans la fiche `refs` (liste `how`), **sans italiques** : la mise en forme APA complète (italiques, retrait suspendu, liens DOI) est prévue dans l'aperçu visuel pas encore publié.
- Signaler le niveau de preuve (solide / nuancé / zone floue) et les transferts incertains (primaire, autre système scolaire).
- Toujours en français ; typographie française (espace fine insécable U+202F avant `? ! ; :` et dans `« »`).

## Deux copies : artifact et dépôt

- La version partagée avec le GT est l'**artifact Claude** « Posture et gestion de classe » (https://claude.ai/artifact/45oXbwUZogK1dpAoaN1thE). Ce dossier est une copie de travail. Au 15.12.2026, l'artifact n'est visible que par Pauline : le partage avec le GT se règle dans claude.ai, pas depuis Claude Code.
- Claude Code a accès aux outils d'artifacts depuis le terminal (vérifié le 15.12.2026) : la récupération et la republication peuvent se faire d'ici, toujours avec la version en ligne comme `base_version`, et seulement sur demande de Pauline.
- **Section Veille** : une tâche planifiée publie le 1er de chaque mois (dès le 1.1.2027) une fiche `veille` **directement dans l'artifact**, pas dans ce dépôt. Convention : la fiche la plus récente est ajoutée juste après `v-methode` (« le plus récent d'abord »). Seules les références entièrement vérifiées y figurent.
- Conséquence : avant toute republication de ce fichier sur l'artifact, récupérer la version en ligne et fusionner, pour ne pas effacer une note de veille. Ne pas modifier ni supprimer les fiches `veille` existantes sans demande de Pauline.
- Après chaque resynchronisation, noter dans le README la version de l'artifact et la date.

## Structure du code

- Un seul fichier `index.html`. Les fiches sont déclarées par des appels `add(famille, id, {...})` dans le script (`t` titre, `one` résumé, `how` points, `l` liens vers d'autres fiches, `src` source). Thème clair et sombre suivant le système (`light-dark()`).
- Modifier de façon ciblée (Edit), ne pas réécrire le fichier.
- Après modification : vérifier avec `open index.html`, en clair et en sombre, à large et à étroite largeur, et contrôler qu'aucun lien interne (`l: [...]`) ne pointe vers un id inexistant.

## Écarts assumés (par rapport à `~/Sites/CLAUDE.md`)

| Point | Valeur ici | Raison / statut |
|---|---|---|
| Ressources externes | Police Schibsted Grotesk chargée depuis Google Fonts | Hérité de l'artifact. À décider : héberger la police dans le dépôt ou passer à la police du socle. Risque : réseau d'école qui bloque Google Fonts (la police système prend alors le relais : `system-ui, sans-serif`). |
| Palette, en-tête, pied de page | Identité propre du GT, pas le socle PL | Site d'un groupe de travail, pas de la suite PL. Non audité par rapport au socle. |
| Licence et crédits | Non définis | À décider avec le GT. |
| Hors ligne (`sw.js`, manifeste) | Absents | Site de consultation, pas un outil de classe. |
| Nom du dossier et du dépôt | `siteGC` (avec majuscules) | Décision de Pauline (15.12.2026). La règle commune demande minuscules et tirets ; écart gardé volontairement. L'adresse GitHub Pages suit cette casse. |

## Références : zones floues connues (au 15.12.2026)

- DOI vérifiés via Crossref le 15.12.2026.
- Numéro de *Résonances* (nov. 2024) inconnu.
- Sous-titre de la Fiche E (Schürch et al., 2024) tronqué.
- Colvin (2004) figure dans la liste mais n'est cité nulle part.
- Liste partielle : Bucheton et Soulé, Wubbels et Brekelmans, Rodet (sans année), Hessels (« à compléter »).

## GitHub

- Compte `7nel`. Dépôt `siteGC`, créé par Pauline (pas encore de suivi git au 15.12.2026) ; ne pas lancer `git init` ni créer le dépôt à sa place. **Ne jamais `git push` sans l'accord explicite de Pauline**, ne jamais forcer un push ni réécrire l'historique.
- Commits petits, messages en français à l'impératif.
- Dépôt **privé par défaut** tant que la licence et la diffusion ne sont pas décidées avec le GT.
