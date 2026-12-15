# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Les enseignants du Cycle d'orientation (CO) de l'établissement, en Valais. Ils consultent le site souvent pressés, entre deux cours ou face à un problème de classe, pour trouver un geste, un protocole, une formulation ou un outil à imprimer.

Publics secondaires : le GT Gestion de classe, qui s'en sert comme base de travail et y suit la veille, et la direction, qui y lit le dispositif (les 9 pistes). Le site est public, mais il n'est pas pensé d'abord pour l'extérieur de l'établissement.

## Product Purpose

Réunir en fiches courtes ce que le GT Gestion de classe a élaboré : postures, gestes professionnels, protocoles, formulations, différenciation, repères pour comprendre les élèves, outils à imprimer et veille mensuelle.

Le site réussit quand :
- un collègue trouve vite une réponse utile à la situation qu'il vit ;
- les outils (canevas, grilles, fiches) sont imprimés et utilisés ;
- l'équipe partage le même langage (postures, gestes, réponse graduée) ;
- les pratiques restent fondées : chaque fiche cite sa source, et la veille tient les connaissances à jour avec un niveau de preuve explicite.

## Positioning

C'est la version en ligne des documents du GT de l'établissement : le dossier des pistes, le répertoire des gestes et la synthèse sur la différenciation. Les fiches renvoient aux mêmes numéros, aux mêmes outils et aux mêmes PDF que le dossier imprimé. Les démarches officielles (crise, sanctions, parents) renvoient au document cantonal au lieu de le résumer.

## Operating Context

- Consultation sur ordinateur, tablette et téléphone, en salle des maîtres ou en classe.
- Entrées : une famille de fiches (table des matières), une situation de classe, ou la recherche.
- Les outils existent en PDF A4 (affiche 1.C en A3), avec un aperçu des pages sur le site ; ils sont imprimés et remplis à la main.
- Une veille mensuelle automatique ajoute une note le 1er du mois dans le dépôt GitHub.
- Le GT valide les contenus en groupe ; plusieurs fiches portent le statut « proposition » ou « projet ».

## Capabilities and Constraints

- Site statique en un seul fichier `index.html` (HTML, CSS et JavaScript sans dépendance), publié par GitHub Pages depuis le dépôt public `7nel/siteGC`.
- Aucune donnée d'élève ni de collègue, nulle part (dépôt public).
- Pas de ressource externe : polices système, pas de bibliothèque ni de suivi.
- Le contenu suit les documents du GT : ne pas inventer de geste, de référence ni de chiffre.
- Undecided : la licence du site et la mention des auteurs, à décider avec le GT.

## Brand Commitments

- Nom : « Posture et gestion de classe », site du GT Gestion de classe.
- L'identité visuelle reprend celle des fiches PDF du dossier du GT (décision de Pauline du 15.12.2026) ; le détail est dans DESIGN.md.
- Ton : direct, concret et bienveillant envers l'enseignant ; pas de jugement sur les élèves, des comportements décrits plutôt que des étiquettes.
- Français de Suisse romande, typographie française.

## Evidence on Hand

- Documents du GT : Dossier des pistes (version 4, 14.12.2026), Répertoire de posture et de gestion de classe (nov. 2026), Synthèse différenciation et posture avec les adolescents.
- 20 outils en PDF dans `outils/`, avec leurs aperçus dans `outils/apercu/`.
- Liste de références APA dans la fiche `refs`. Quelques références sont encore incomplètes ou en attente : voir CLAUDE.md.
- Pas de témoignage, de statistique d'usage ni d'évaluation du site : ne pas en inventer.

## Product Principles

1. Partir de la situation de l'enseignant : chaque fiche répond à « que faire maintenant ? » en peu de lignes.
2. Fidélité aux documents du GT : même vocabulaire, mêmes numéros et mêmes outils que le dossier imprimé.
3. Des preuves explicites : chaque fiche cite sa source, et la veille dit ce qui est solide et ce qui reste flou.
4. Respect des élèves et des collègues : on décrit des comportements, jamais des personnes, et aucune donnée personnelle.
5. Renvoyer au cadre officiel (document cantonal) au lieu de le remplacer.

## Accessibility & Inclusion

Les règles communes de `~/Sites/CLAUDE.md` s'appliquent : WCAG 2.2 AA, texte courant à 18 px, interligne d'au moins 1,5, pas de texte justifié ni de capitales espacées, navigation au clavier complète, et typographie française (espace fine insécable avant `; : ? !` et à l'intérieur des guillemets, apostrophe ’). Aucun besoin particulier n'a été signalé en plus.
