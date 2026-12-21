---
name: Posture et gestion de classe
description: Le classeur en ligne du GT Gestion de classe, dans le style de ses fiches PDF.
colors:
  dossier-green: "#1f4a3d"
  dossier-green-night: "#9ccab6"
  rust-numeral: "#a9582f"
  rust-numeral-night: "#e79c72"
  page: "#f6f5f2"
  page-night: "#0f1916"
  paper: "#ffffff"
  paper-night: "#16231f"
  ink: "#2b2925"
  ink-night: "#ebe7e0"
  muted: "#6e675e"
  muted-night: "#a8b1ab"
  sage-tint: "#e9f0ec"
  sage-tint-night: "#1d3029"
  rule: "#d9d4cc"
  rule-night: "#2d3f38"
  warm-tint: "#f7ede7"
  warm-tint-night: "#2c201a"
  band: "#1f4a3d"
  band-night: "#13302a"
  band-lede: "#d6e2dc"
typography:
  display:
    fontFamily: "Georgia, \"Times New Roman\", serif"
    fontSize: "clamp(38px, 5.4vw, 60px)"
    fontWeight: 400
    lineHeight: 1.06
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Georgia, \"Times New Roman\", serif"
    fontSize: "clamp(32px, 5vw, 46px)"
    fontWeight: 400
    lineHeight: 1.1
  title:
    fontFamily: "Georgia, \"Times New Roman\", serif"
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.2
  subtitle:
    fontFamily: "Georgia, \"Times New Roman\", serif"
    fontSize: "21px"
    fontWeight: 400
    lineHeight: 1.25
  lede:
    fontFamily: "Georgia, \"Times New Roman\", serif"
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  numeral:
    fontFamily: "Georgia, \"Times New Roman\", serif"
    fontSize: "44px"
    fontWeight: 400
    lineHeight: 1
  body:
    fontFamily: "Arial, \"Helvetica Neue\", Helvetica, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Arial, \"Helvetica Neue\", Helvetica, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  sm: "3px"
spacing:
  xs: "8px"
  sm: "14px"
  md: "18px"
  lg: "28px"
  xl: "48px"
components:
  button-download:
    backgroundColor: "{colors.dossier-green}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: "0 18px"
    height: "46px"
  filter-segment:
    backgroundColor: "transparent"
    textColor: "{colors.dossier-green}"
    rounded: "{rounded.sm}"
    padding: "8px 14px"
    height: "44px"
  filter-segment-pressed:
    backgroundColor: "{colors.dossier-green}"
    textColor: "{colors.paper}"
  input-search:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "10px 14px 10px 40px"
    height: "46px"
  phrase-box:
    backgroundColor: "{colors.sage-tint}"
    textColor: "{colors.ink}"
    typography: "{typography.lede}"
    rounded: "{rounded.sm}"
    padding: "14px 18px"
  caution-box:
    backgroundColor: "{colors.warm-tint}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "14px 18px"
---

# Design System: Posture et gestion de classe

## Overview

**Creative North Star: "Le classeur de salle des maîtres"**

Le site est le classeur que l'équipe partage : des onglets numérotés, des fiches rangées dans le même ordre que le dossier imprimé du GT, et une page qu'on ouvre directement au bon endroit. L'accueil fait office de couverture et de sommaire : une bande verte avec le titre et la recherche, puis un sommaire en deux colonnes, une par sous-groupe du GT (Posture de leader, Gestes professionnels), puis les situations de classe et les ressources. Chaque fiche s'ouvre comme une page du classeur, avec une barre qui permet de revenir en arrière, à l'accueil ou à la famille.

Le ton est posé et chaleureux, sans décor. La chaleur vient des fonds vert pâle sous les phrases à dire, de la rouille des numéros et de la serif des titres, jamais d'une ombre, d'une illustration ou d'un effet. La typographie et les filets portent toute la hiérarchie, comme sur les fiches PDF.

Rejets confirmés : l'allure de site généré (cartes arrondies à gros chiffres, pastilles, surtitres, barres de couleur à gauche, icônes faites de caractères unicode) et les polices chargées depuis l'extérieur.

**Key Characteristics:**
- Georgia pour tout ce qui structure (titres, numéros, phrases à dire), Arial pour le texte courant.
- Vert du dossier pour les titres et les filets, rouille pour les numéros, rien d'autre en couleur.
- Filets plutôt que cartes, angles presque droits (3 px), aucune ombre.
- Une page par fiche, avec une barre de navigation collante.
- Clair et sombre suivent le système ; le sombre est le même classeur, la nuit.

## Colors

Deux couleurs d'encre issues du dossier imprimé, posées sur un papier neutre ; chaque token a sa valeur de nuit, appliquée par `light-dark()`.

### Primary
- **Vert du dossier** (dossier-green ; nuit : dossier-green-night) : titres, filets structurants (1,5 px), liens, bouton PDF, filtre sélectionné, bande d'en-tête et pied de page. C'est la voix du GT.

### Secondary
- **Rouille des numéros** (rust-numeral ; nuit : rust-numeral-night) : grands numéros de la table des matières, numéros des gestes et des étapes, puces des listes. Jamais en texte courant, jamais sur le fond vert pâle en petite taille (4,4:1).

### Neutral
- **Page** (page) : fond de l'accueil, un blanc à peine gris, pas crème.
- **Papier** (paper) : fond des pages de fiche et du champ de recherche.
- **Encre** (ink) : texte courant.
- **Gris d'annotation** (muted) : compteurs, sources, sous-titres, méta. Au moins 4,8:1 sur toutes les surfaces.
- **Vert pâle** (sage-tint) : phrases à dire, encadré « Besoin de souffler », survol des lignes.
- **Rose chaud** (warm-tint) : encadrés de mise en garde.
- **Filet** (rule) : séparateurs fins entre les lignes, décoratifs.
- **Bande** (band) et **texte de bande** (band-lede) : en-tête et pied de page ; le texte y est blanc ou band-lede.

### Named Rules
**La règle des deux encres.** Seuls le vert et la rouille portent de la couleur. Toute nouvelle teinte doit d'abord exister dans le dossier imprimé du GT.

**La règle de la rouille comptée.** La rouille ne sert qu'à numéroter : si un élément n'est pas un numéro ou une puce, il n'est pas rouille.

## Typography

**Display Font:** Georgia (avec Times New Roman, serif)
**Body Font:** Arial (avec Helvetica Neue, Helvetica, sans-serif)

**Character:** Le couple des fiches PDF : une serif de livre, non grasse, pour structurer et pour les phrases qu'on prononce, et une linéale neutre pour lire vite. Deux polices système, aucune ressource externe.

### Hierarchy
- **Display** (400, clamp 38–60 px, 1,06) : le titre du site, en blanc sur la bande.
- **Headline** (400, clamp 32–46 px, 1,1) : le titre de chaque page de fiche (`h1`).
- **Title** (400, 24 px, 1,2) : noms des familles dans la table des matières ; titres de section de l'accueil à 28 px.
- **Subtitle** (400, 21 px, 1,25) : intertitres des fiches (`h2`) : « Comment », « Vigilance », « Voir aussi ».
- **Lede** (400, 21 px, 1,45) : phrase-clé sous le titre des fiches, en couleur du texte (plus en gris) ; phrases à dire à 19 px ; titres des gestes dans une page de groupe à 23 px. Tailles d'appoint : 16 px (champ de recherche, pour éviter le zoom iOS), 17 px (liens « Voir aussi »).
- **Numeral** (400, 44 px, 1) : numéros 1 à 8 de la table des matières ; 19 px dans les listes.
- **Body** (400, 18 px, 1,55) : texte courant, lignes de 52 à 72 caractères.
- **Label** (400, 15–16 px, 1,5) : compteurs, sources, méta, raccourcis, filtres.

### Named Rules
**La règle de la serif qui parle.** Ce qu'on dit à un élève est en Georgia sur vert pâle, entre guillemets ; ce qu'on fait (un geste) est sans guillemets.

**La règle du chiffre seul.** Les numéros n'ont pas de zéro initial : Georgia dessine des chiffres bas, et « 01 » se lirait « o1 ».

**La règle française.** Espace fine insécable (U+202F) avant `; : ? !` et dans « », apostrophe ’, jamais de capitales espacées ni de texte justifié.

## Layout

Accueil : conteneur de 1180 px centré, marges de 5 vw (16 px au minimum). L'en-tête est une grille de deux colonnes (titre et phrase d'introduction à gauche, recherche de 240 à 340 px à droite) qui passe en une colonne sous 860 px. Le sommaire est une grille de colonnes de 420 px au minimum (deux colonnes sur ordinateur, une sur téléphone), chaque colonne coupée en petits intertitres gris (Repères, puis les entrées numérotées en rouille), les situations des colonnes de 270 px (quatre colonnes sur ordinateur).

Pages de fiche : colonne de lecture de 820 px centrée, marges de 4 vw (20 px au minimum), 72 px d'air en bas. La barre du haut est alignée sur cette colonne. Les liens « Voir aussi » forment une grille de colonnes de 240 px.

Rythme : 8, 14, 18, 28 et 48 px. Cibles tactiles de 44 px au minimum. Aucun défilement horizontal à 500 px ; les tableaux défilent dans leur propre cadre.

## Elevation & Depth

Le système est plat : aucune ombre. La profondeur vient de l'alternance de surfaces (page, papier, vert pâle, bande verte) et des filets : un filet vert de 1,5 px ouvre une section ou encadre un tableau, un filet gris de 1 px sépare des lignes. La barre des fiches reste collée en haut, séparée par son filet vert.

### Named Rules
**La règle du papier plat.** Si un élément a besoin de se détacher, on lui donne un fond (vert pâle, papier) ou un filet, jamais une ombre.

## Shapes

Angles presque droits (3 px) pour tout ce qui a un fond : champ de recherche, bouton PDF, filtres, encadrés. Les lignes de liste n'ont pas de bord propre, seulement un filet en dessous. Les icônes sont dessinées en SVG au trait (flèche, maison, loupe, chevron), de 16 à 18 px, jamais des caractères.

## Components

### Buttons
- **Shape:** angles de 3 px.
- **Primary (PDF) :** aplat vert du dossier, texte blanc en gras, 46 px de haut, 18 px de marge latérale.
- **Hover / Focus :** léger éclaircissement au survol ; focus visible par un contour vert de 2 px décalé de 3 px (blanc sur les bandes vertes).
- **Liens d'action :** texte souligné d'un trait fin (« Voir les références », « Besoin de souffler », raccourcis « Fréquent »), en gras dans le pied de page.
- **Barre des fiches :** boutons sans fond (flèche, Accueil, loupe, Imprimer), un filet gris apparaît au survol.

### Chips
- **Filtres par moment :** boutons accolés en segments, contour vert ; le segment choisi est plein, vert, texte blanc. Pas de pastilles arrondies.

### Cards / Containers
- **Corner Style:** pas de carte. Les fiches d'une famille sont des lignes séparées par un filet : titre en gras, résumé en gris dessous, numéro rouille devant pour les gestes.
- **Background:** transparent ; au survol, le titre se souligne.
- **Encadrés :** seule la phrase « À dire » va sur vert pâle en Georgia ; un « Exemple » (geste à faire) reste en Arial sans fond. Le rose chaud est réservé aux mises en garde (« Vigilance ») et à l'urgence ; son intitulé est en encre (la rouille sur rose ne fait que 4,4:1). Le statut d'une piste n'est pas un encadré : il suit le numéro dans la ligne grise sous le titre. Teintes d'appoint : #c9d9d1 (petit texte du pied de page), #8fb5a6 (bord du champ de recherche en sombre). Le pied de page en thème sombre utilise #0a1310, plus foncé que `band-night`, pour se détacher de la page.
- **Internal Padding:** 14 × 18 px pour les encadrés.

### Inputs / Fields
- **Style:** champ blanc sur la bande verte, angles de 3 px, loupe verte à gauche ; bord transparent en clair, vert clair en sombre (6,3:1 sur la bande).
- **Focus:** contour blanc sur la bande.
- **Résultats :** panneau blanc sous le champ, avec le nombre de fiches trouvées, et des situations proposées quand rien ne correspond.

### Navigation
- **Table des matières :** grand numéro rouille, nom de famille en Georgia verte, description en Arial, compteur gris à droite. Au survol, fond vert pâle et numéro qui avance de 3 px (0,15 s).
- **Situations :** lignes à filet avec un chevron vert à droite, qui avance de 5 px au survol.
- **Barre des fiches :** flèche « Page précédente » (historique du navigateur), « Accueil », fil cliquable vers la famille, loupe, « Imprimer ».

### Tableau du dossier
- Filet vert de 1,5 px en haut et en bas, en-têtes verts, lignes séparées par des filets gris, texte à 16 px. Dans une colonne « Geste », un numéro devient un lien vers la fiche du geste.

## Do's and Don'ts

### Do:
- **Do** reprendre le vert du dossier (#1f4a3d) et la rouille (#a9582f) des fiches PDF, et leurs valeurs de nuit.
- **Do** séparer par des filets (1 px gris, 1,5 px vert) plutôt que par des cartes.
- **Do** mettre les phrases à dire en Georgia sur vert pâle, entre « ».
- **Do** dessiner les icônes en SVG au trait.
- **Do** garder les mouvements courts (0,15 s), coupés si l'utilisateur demande moins d'animations.

### Don't:
- **Don't** ajouter de cartes arrondies à gros chiffres, de pastilles (seule exception, demandée le 21.12.2026 : le petit rond de statut des pistes, `.pst`), de surtitres ni de barre de couleur à gauche.
- **Don't** utiliser d'ombre portée.
- **Don't** charger de police ou de ressource externe.
- **Don't** mettre de rouille en texte courant, ni sur vert pâle en petite taille.
- **Don't** écrire les numéros avec un zéro initial.
