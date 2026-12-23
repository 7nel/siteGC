# Posture et gestion de classe — règles du projet

Ce fichier complète les règles communes de `~/Sites/CLAUDE.md`, qui s'appliquent aussi ici. Les écarts sont déclarés plus bas.

## Contexte

- Site du groupe de travail « Gestion de classe » d'un Cycle d'orientation (CO, 9e–11e HarmoS, Valais). Sous-groupe de Pauline : « posture de leader », au sens du leadership **en classe** (face aux élèves), pas auprès des collègues.
- Public : enseignant·e·s du CO (pas les élèves). Lecture sur ordinateur, tablette et téléphone ; pas de vue projetée.
- Ce n'est pas un outil de la suite PL : pas de préfixe `PL-`.
- Dossier local : `~/Sites/siteGC` (renommé le 15.12.2026, anciennement `PL-GC`). Dépôt GitHub : `7nel/siteGC`, même nom et même casse que le dossier (GitHub Pages distingue majuscules et minuscules).
- `PRODUCT.md` (public, objectifs, principes) et `DESIGN.md` (style visuel, « le classeur de salle des maîtres ») décrivent le site pour les retouches et les critiques Impeccable (15.12.2026). Les tenir à jour quand le public ou le style change. Le fichier `.impeccable/design.json` est généré et n'est pas suivi par git.

## Exigences (règles du projet)

- **Rigueur absolue** : c'est un travail professionnel, partagé avec des collègues.
- **Structure claire et organisation lisible** : fiches courtes, liens entre fiches cohérents, pas de doublon.
- **Tout vérifier scrupuleusement** : chaque affirmation, chaque lien interne, chaque référence. Ne jamais inventer une référence, un DOI, une page ou une année ; si ce n'est pas vérifiable, l'écrire.
- **APA 7** pour toutes les références (DOI sous la forme `https://doi.org/...`). Sources à comité de lecture de préférence. Dans la version copiée le 15.12.2026, les références sont des chaînes simples dans la fiche `refs` (liste `how`), **sans italiques** : la mise en forme APA complète (italiques, retrait suspendu, liens DOI) est prévue dans l'aperçu visuel pas encore publié.
- Signaler le niveau de preuve (solide / nuancé / zone floue) et les transferts incertains (primaire, autre système scolaire).
- Toujours en français ; typographie française (espace fine insécable U+202F avant `? ! ; :` et dans `« »`).

## Publication : dépôt GitHub et GitHub Pages

- La source unique est le dépôt **`7nel/siteGC`** (public), branche `main`. Le site est publié par GitHub Pages à l'adresse **https://7nel.github.io/siteGC/** ; chaque push sur `main` le met à jour.
- **Section Veille** : la tâche planifiée « Veille mensuelle rigoureuse » (le 1er de chaque mois, 7 h 43, Europe/Zurich) clone le dépôt, ajoute la fiche `veille` du mois écoulé et ses références vérifiées dans `index.html`, puis commit et push sur `main`. Convention : la fiche la plus récente est ajoutée juste après `v-methode` (« le plus récent d'abord »). Seules les références entièrement vérifiées y figurent. Première note (novembre 2026, `v-2026-11`) faite le 15.12.2026, à partir des résumés seulement (éditeurs inaccessibles en lecture automatique ; résumés lus via Crossref et OpenAlex).
- Avant de travailler en local : `git pull`, pour récupérer la fiche de veille du mois. Ne pas modifier ni supprimer les fiches `veille` existantes sans demande de Pauline.
- L'**artifact Claude** « Posture et gestion de classe » (https://claude.ai/artifact/45oXbwUZogK1dpAoaN1thE) est une copie secondaire. Pauline a décidé le 15.12.2026 de ne plus le tenir à jour : ne pas le republier sans demande explicite. Dernière version publiée : 1797362910-36aa (commit ad948b3).

## Structure du code

- `index.html` contient tout le site. Les fiches sont déclarées par des appels `add(famille, id, {...})` dans le script (`t` titre, `one` résumé, `how` points, `l` liens vers d'autres fiches, `src` source). Thème clair et sombre suivant le système (`light-dark()`).
- `outils/*.pdf` : un PDF par outil, découpé sans retouche dans `Dossier_des_pistes.pdf` (version 4, 14.12.2026, dossier GT de Pauline). Pages : 1.A p. 7 ; 1.B p. 8–10 ; 2.A p. 11–12 ; 2.B p. 13 ; 2.C p. 14 ; 3.A p. 15 ; 3.B p. 16 ; 3.C p. 17 ; 3.D p. 18 ; 4.A p. 19–21 ; 4.B p. 22 ; 6.A p. 23–24 ; 7.A p. 25 ; 7.B p. 26 ; 7.C p. 27. La table `PDF` du script fait le lien (nom de fichier, nombre de pages). Si le dossier change, redécouper les pages et mettre à jour cette table. 9.A, 9.B et l'auto-observation ne sont pas dans le dossier : mis en page le 15.12.2026 dans le style du dossier (Georgia et Arial, vert #1F4A3D, rouille #A9582F) depuis `outils/src/*.html` + `style.css`, imprimés en PDF A4 avec Chrome (`--print-to-pdf --no-pdf-header-footer`). Textes repris sans réécriture de la synthèse (§2, §7) et du répertoire (§6) ; les tableaux d'en-tête (« À quoi elle sert »…) sont rédigés par Claude, à relire. 1.C : affiche A3 fournie par Pauline en PDF le 15.12.2026 (`outils/1c-affiche-postures-a3.pdf`, copiée telle quelle). 8.A reste hors du site. Aucun nom d'élève ni de collègue dans ces PDF (vérifié le 15.12.2026) ;
- `outils/apercu/<nom>-<n>.jpg` : une image par page de chaque PDF (900 px de large, 1400 px pour l'affiche 1.C), affichée sous « Aperçu » dans la fiche ; un clic ouvre le PDF. Générées avec PDFKit (script JXA). **Si un PDF change, régénérer ses images.**
- Identité visuelle (décision de Pauline du 15.12.2026) : celle des fiches PDF du dossier. Titres en Georgia 400 vert `#1F4A3D`, texte en Arial 18 px, rouille `#A9582F` pour les numéros, gris `#6E675E` pour le secondaire, filets fins `#D9D4CC` et filets verts 1,5 px, angles droits (rayon 3 px), pas de cartes ni de pastilles. Thème sombre : fond vert très foncé, titres `#9CCAB6`, rouille `#E79C72`. Tokens dans `:root` (`--page`, `--paper`, `--ink`, `--muted`, `--green`, `--rust`, `--tint`, `--rule`, `--warm`).
- Structure (16.12.2026, validée par Pauline) : sommaire en deux colonnes, une par sous-groupe du GT.
  - **Posture de leader** : Repères (« Notre point de départ » `pi0`, Postures), puis les pistes 1 à 9 (`PISTES`, pages `pi1`…`pi9`, numéros rouille). Une page de piste reste légère : statut, idée, « Ce qu'elle apporte », limite (seulement quand le dossier en donne une : pistes 3 et 7), outils en simple liste vers leur page `o-XX`, appuis, piste précédente et suivante.
  - **Gestes professionnels** : Repères (Principes et plan, Protocoles, Formulations), puis les 24 gestes en quatre groupes numérotés par plage (1–5, 6–13, 14–19, 20–24 ; catégories `g-cadre`, `g-presence`, `g-engagement`, `g-ecarts`, avec `of:"gestes"` et `fam`), puis Comprendre et différencier numéroté 1 à 4 (Repères pour la différenciation, Les adolescents, Les pièges, Le cadre suisse).
  - Les gestes d'un groupe tiennent sur une seule page ; un lien vers un geste (`g12`) ouvre la page du groupe à la hauteur du geste. Les formulations tiennent sur une seule page.
  - La piste 9 (proposition du GT) et la famille « Repères pour la différenciation » (le contenu de la synthèse) coexistent : la page de la piste renvoie à la famille.
  - Textes de Claude à valider : phrases sous les colonnes, intertitres, descriptions des groupes de gestes, appuis de la piste 9, dix attitudes et sept idées condensées.
- Pages (16.12.2026) : sous le titre, la phrase-clé (`.one`) en Georgia couleur du texte, plus en gris. Statut des pistes et vigilances dans le même encadré rosé (`.warn`, intitulé rouille). Dans les listes, l'intitulé avant « : » passe en gras (`emph()`). Les listes numérotées ont un titre propre : « Pas à pas » (protocoles), « Semaine par semaine » (plan), « Les dix attitudes ». La catégorie des pistes s'appelle « Posture de leader », comme la colonne.
- Critique n° 3 (16.12.2026, 26/40) corrigée :
  - « Imprimer » devient « Imprimer le PDF » sur une page d'outil et ouvre le PDF.
  - « Besoin de souffler » : numéros d'urgence en tête, en liens `tel:`.
  - Le bouton « J’ai une situation » (`#sitbtn`) a été retiré le 16.12.2026 (voir critique n° 4).
  - Sommaire : les deux colonnes partagent une sous-grille (`grid-template-rows:subgrid`), si bien que « Pour commencer » et « Les pistes / Les 24 gestes » sont à la même hauteur ; la liste des pistes s’étend sur les deux derniers blocs (`#colA2{grid-row:span 3}`).
  - Navigation par vrais liens : les `button[data-id|data-cat]` sont convertis en `<a href="#…">` par `toLink()` (MutationObserver) ; clic simple intercepté, clic avec modificateur laissé au navigateur (nouvel onglet). Fil d'Ariane en `<nav>`. DOI cliquables dans les références.
  - Le geste visé par un lien est surligné brièvement (`.gx.hit`).
  - « Document cantonal » rangé dans Références (plus dans les outils, qui sont 19).
- Restes de la critique n° 3 (16.12.2026) : intertitres des colonnes « Pour commencer » (le mot « Repères » est réservé à la famille différenciation) ; une recherche sans résultat propose les situations dont les fiches contiennent les mots tapés (`sugg()`). Textes de Claude à valider : phrase d'en-tête (« Partez de la situation que vous vivez, ou ouvrez le dossier du GT ci-dessous »), sous-titres des colonnes, note sur les statuts dans « Notre point de départ ».
- Cahier des charges du 16.12.2026 (lots 1 à 5, non poussés avant relecture de Pauline) :
  - Un seul landmark `main` à la fois : `#main` (accueil) et `#panel` (fiche) reçoivent `role="main"` tour à tour (`setMain()`). Lien d’évitement `#skip`.
  - Recherche : tous les mots tapés doivent figurer dans la fiche (`words()`, préfixes de 6 lettres, mots courants ignorés) ; sans résultat, seules les situations pertinentes, puis le lien « Toutes les situations ».
  - Champs de fiche ajoutés : `tl` (titre du tableau), `more` (sections supplémentaires `[titre, texte ou liste]`), `pre` (section en tête, page Références), `origine` (pistes), `stat` (`lit`, `gt`, `pp`, valeur par défaut selon la famille dans `STATDEF`) et `hors` (« Complément hors documents du GT, à valider »).
  - Les points `how` d’un geste s’affichent sur la page de son groupe (« Comment »).
  - Accueil : sous l’en-tête, trois entrées (`.entries`, `.entry`) : Je vis une situation, Je cherche un geste ou un outil, Je veux approfondir. Ne pas réutiliser les classes `.en` et `.ent`, prises par le sommaire. Depuis le 16.12.2026, ces entrées forment un menu d’une ligne sous la bande verte (demande de Pauline : « plus un menu ») : libellé blanc en gras (Situation, Geste ou outil, Approfondir) suivi de liens gris clair #c9d9d1, blancs au survol, groupes séparés par des filets ; « Repères pour la différenciation » y devient « Différenciation ». Libellés courts rédigés par Claude, à valider. Le menu est une barre pleine largeur au bas de l’en-tête (`.menubar`, fond vert assombri `rgb(0 0 0/.16)`, filet fin en haut, d’un bord à l’autre de la fenêtre) ; l’en-tête n’a plus de marge sous le menu. Depuis le 16.12.2026, le menu reste toujours sur une ligne, en trois états choisis par mesure (`fitMenu` dans le script, attribut `data-m` de `.menubar`) : `full` (tout visible) ; `titles` (titres seuls, liens dans une liste déroulante au clic, bouton `.en-b`) ; `burger` (bouton « Menu », groupes empilés une fois ouvert). Échap et un clic ailleurs referment.
  - Textes de Claude à valider : phrase d’en-tête (« Le site du groupe de travail… »), libellés des trois entrées, titres des sections ajoutées (« Trois critères propres à l’élève », « Ce que montrent les modèles étudiés », « Quatre plans de rétroaction (Rodet) »), libellés des mentions `hors`.
- Critique n° 4 (16.12.2026, 26/40), corrections :
  - Recherche (18.12.2026) : elle lit aussi les appuis, limites, « À créer », sources et mentions des fiches ; chaque résultat affiche sa catégorie au-dessus du titre (`.card .ck`), pour distinguer une situation d’un protocole du même nom.
  - Recherche : un mot n’est trouvé qu’en début de mot (`reW()`), résultats classés (titre, puis phrase-clé, puis texte), sans résultat : situations proches et « Toutes les situations » (la liste « Situations fréquentes » `FREQ` a été retirée le 16.12.2026).
  - Bouton `#sitbtn` retiré (décision de Pauline : garder les trois entrées). La recherche reste toujours à côté du titre (demande de Pauline du 16.12.2026) : sous 860 px, deux colonnes (titre, recherche `minmax(160px,40%)`), résultats sur toute la largeur en dessous, texte d’exemple raccourci en « Rechercher ». **Jamais de situations fréquentes sous la recherche** (décision ferme de Pauline du 16.12.2026 : bloc `.mobsit` et liste `FREQ` supprimés, ne pas les rétablir). L’entrée « Situation » du menu reste visible (demande de Pauline du 16.12.2026), phrase d’accueil supprimée le 16.12.2026 à la demande de Pauline (l’origine du site reste dans la colonne « Le GT » du pied de page).
  - Les boutons convertis en liens par `toLink()` perdent les règles écrites pour `button` : écrire les sélecteurs pour `a` aussi (`.breath :is(button,a)`, `footer .tl`, `.bar .crumb .cl`).
  - Statut des connaissances : « Proposition pratique » renommé « Adaptation pratique » (décision de Pauline) ; le libellé renvoie à la légende des Références ; la mention `hors` suit la vigilance.
  - `emph()` accepte les parenthèses et « al. (année) » dans l’intitulé. Lignes de méta : « Moment : avant ». Nombres du sommaire en `aria-hidden`.
- Accueil : en-tête en bande verte (`--band`), puis le sommaire, puis « J'ai une situation » (liste à filets ; « Besoin de souffler » dans un encadré `--tint`). Le nombre de fiches est calculé (`count()`). Survols : fond `--tint`, chiffre ou flèche qui avance (0,15 s). Pied de page en bande verte.
- Fiches en pages (15.12.2026) : une fiche ou une famille remplace l'accueil (`body.reading`), avec une barre collante : flèche « Page précédente » (historique du navigateur, `pushState` à chaque ouverture), bouton « Accueil », fil, « Imprimer ». Le bouton retour du navigateur marche aussi. Au retour à l'accueil, la position de défilement et le focus sont restaurés.
- Critique n° 2 (15.12.2026, 28/40), corrections : titre de page en `h1#ptitle` et intertitres en `h2` ; panneau `role="main"` ; zone `#live` (classe `.sr`) qui annonce le nombre de fiches après un filtre ou une recherche ; fil cliquable (`.cl`) et loupe `#find` dans la barre ; numéros de gestes sans zéro initial (`+f.no`) ; dans les tableaux, une colonne « Geste » avec un numéro devient un lien (`tcell`, classe `.tg`) ; raccourcis « Fréquent » (4 situations) sous la recherche ; colonne « Le GT » dans le pied de page (texte validé par Pauline le 15.12.2026).
- Typographie : apostrophe typographique ’ dans tous les textes (plus d'apostrophe droite entre deux lettres). La recherche convertit ’ en ' avant de comparer : garder ce `replace` dans `norm`. Nouvelles fiches et veille : écrire ’.
- Exemples de gestes : la liste `ACT` du script désigne ceux qui décrivent une action (affichés sans guillemets, titre « Exemple ») ; les autres sont des phrases à dire (« À dire », entre guillemets). Ajouter l'id d'un nouveau geste à `ACT` si son exemple est une action.
- Listes numérotées en retrait suspendu (16.12.2026, demande de Pauline) : le numéro rouille sort dans la marge et tout le texte qui suit s’aligne sur le début du titre. Gestes (`.gx`, 44 px), fiches numérotées des situations (`.card:has(.no)`, 34 px), pas à pas (`.step`, colonne de 34 px). Dans le sommaire, les titres de la colonne Gestes professionnels (plages de gestes et « Comprendre et différencier ») partagent une colonne de numéros de 60 px.
- Typographie : texte courant 18 px, rien sous 15 px ; espaces fines insécables (U+202F) partout, y compris dans le code des gabarits.
- Bouton « Imprimer » dans le panneau : `window.print()` avec une feuille `@media print` qui n'imprime que la fiche ouverte, en clair.
- Modifier de façon ciblée (Edit), ne pas réécrire le fichier.
- Après modification : vérifier avec `open index.html`, en clair et en sombre, à large et à étroite largeur, et contrôler qu'aucun lien interne (`l: [...]`) ne pointe vers un id inexistant.

- Critique n° 6 (18.12.2026, 25/40, point de vue d’un nouveau venu), corrections validées par Pauline (plan accepté) :
  - Sous-titres des colonnes : « **Pour l’équipe** : 9 pistes que le groupe de travail (GT)… » et « **Pour ma classe** : 24 gestes, des protocoles, des outils à imprimer… » (repère de public dans le sous-titre, pas d’étiquette au-dessus du titre). Famille `postures` renommée « Postures en classe ».
  - Menu en quatre groupes : Situation ; Geste ou outil ; Posture de leader (Point de départ et pistes, Postures en classe) ; Approfondir (Différenciation, Références, Veille, Mode d’emploi).
  - Fiche `aide` « Mode d’emploi du site » (famille `references`) : trois manières d’entrer et glossaire (GT, piste, posture, geste, protocole, formulation, outil, statut). Liée depuis le menu et le pied de page. Exclue des résultats ordinaires de la recherche ; trouvée par les mots aide, mode d’emploi, glossaire, GT.
  - Recherche : synonymes `SYN` (imprimer/pdf/outil → catalogue ; retard ; téléphone/portable ; insolent ; débutant/nouvel). Les cibles des synonymes sont des choix de Claude, à valider.
  - Accueil : « à lire d’abord » retiré ; nombres étiquetés (« 3 fiches », « 19 outils », « gestes 1 à 5 ») ; « Outils à imprimer » dans « Pour commencer » de la colonne de droite.
  - Catalogue des outils en deux groupes (`CLASSE`) : Pour ma classe (1.A, 1.B, 4.A, 4.B, 9.A, 9.B, auto-observation) ; Pour l’équipe (les autres, dont 1.C, destinée à la salle des maîtres). Bouton « Télécharger le PDF (n pages) ».
  - Statut des connaissances suivi d’une glose (`STATX`) ; « institutionnalisation » glosé ; situations : « Pour aller plus loin, dans cet ordre » et « Le protocole complet du répertoire : … ». Aucune étape « Pas à pas » n’est liée à un geste : aucun intitulé ne correspond exactement à un geste du répertoire.
  - Titre de l’onglet = titre de la fiche ouverte. Appuis des pistes limités à 68 caractères par ligne.
  - Textes de Claude à valider : sous-titres des colonnes, fiche Mode d’emploi, gloses, regroupement des outils.

- Critique n° 7 (18.12.2026, 26/40), corrections choisies par Pauline :
  - Postures : restent dans la colonne de gauche ; sous-titre complété (« …et les postures en classe sur lesquelles elles s’appuient »).
  - Menu aligné sur les colonnes : « Gestes professionnels » (Les 24 gestes, Protocoles, Formulations, Outils à imprimer, Différenciation), « Posture de leader », « Approfondir » (Références, Veille, Mode d’emploi). Le mode d’emploi nomme les colonnes par leurs titres visibles.
  - Doublons gardés et nommés : protocoles « Obtenir le silence (protocole) » et « Refus de travail (protocole) » ; le lien depuis la situation retire « (protocole) ».
  - Recherche : synonymes ajoutés (harcèlement, violence → Crise, Conflit, document cantonal ; stress, épuisement, burn-out → Besoin de souffler ; bruit, élèves qui parlent → Bavardage, Silence ; début de cours → Démarrer le cours) ; mots vides ignorés (`STOP2`) ; sans fiche contenant tous les mots, les plus proches sont proposées ; message exact ; « Crise d’un élève » et « Besoin de souffler » toujours proposés quand rien n’est trouvé. Le message précédent avait une espace normale avant « : », corrigé.
  - Fil d’Ariane : séparateur « › », « Gestes › groupe » pour les gestes, « Situations » cliquable, « Aide » pour le mode d’emploi (label « Aide » aussi dans les résultats).
  - Catalogue : « 19 outils en PDF », nombre de pages sur chaque ligne, phrase sur le 8.A en bas de page.
  - Non fait : nom du site dans la barre des fiches (la barre n’a pas la place sur téléphone ; le titre d’onglet le porte) ; numéros 1 à 4 de « Comprendre et différencier » (non retenu) ; loupe qui ramène à l’accueil.

## Écarts assumés (par rapport à `~/Sites/CLAUDE.md`)

| Point | Valeur ici | Raison / statut |
|---|---|---|
| Palette, polices, en-tête, pied de page | Identité des fiches PDF du GT (Georgia, Arial, vert et rouille), pas le socle PL | Site d'un groupe de travail, pas de la suite PL. Polices système : aucune ressource externe. |
| Licence et crédits | Non définis | À décider avec le GT. |
| Hors ligne (`sw.js`, manifeste) | Absents | Site de consultation, pas un outil de classe. |
| Nom du dossier et du dépôt | `siteGC` (avec majuscules) | Décision de Pauline (15.12.2026). La règle commune demande minuscules et tirets ; écart gardé volontairement. L'adresse GitHub Pages suit cette casse. |

## Références : zones floues connues (au 15.12.2026)

- Liste `refs` complétée le 15.12.2026 : toutes les sources datées citées dans les fiches y figurent, sauf celles ci-dessous. DOI vérifiés via Crossref ; ouvrages vérifiés par notices de bibliothèque ou d'éditeur.
- 18.12.2026 : ajout des 13 sources citées dans les pistes et dans `d-def` (Bandura, Burgess et al., Edmondson, Gaudreau & Nadeau, Gross & John, Ingersoll & Strong, Korthagen & Kessels, Maslach & Jackson, Payette & Champagne, Prud’homme et al., Reeve & Cheon, Ryan & Deci, Simonsen et al.). DOI et résumés vérifiés via Crossref et OpenAlex ; Bandura (W. H. Freeman, 1997) par WorldCat ; Payette & Champagne (PUQ, 1997) par Open Library. Phrases du site corrigées pour coller aux résumés : Burgess (ce sont les élèves des observateurs qui progressent), Reeve & Cheon (51 interventions dont 38 essais randomisés), Ingersoll & Strong (engagement et maintien, pratiques, résultats des élèves), Prud’homme et al. (appel « Prud’homme, Martineau et al. » remplacé).
- Gaudreau & Nadeau (2015) : dernière page non vérifiée (Cairn bloque la lecture ; l’article suivant du n° 72 commence p. 47), d’où une référence sans pages. Le résumé ne nomme pas la « consultation de groupe » citée dans la piste 5 : à contrôler dans le texte intégral.
- Simonsen et al. (2008) : Crossref et OpenAlex donnent le n° 1, les notices de bibliothèque le n° 3 (p. 351–380, ce qui exclut un n° 1) : n° 3 retenu.
- Maslach & Jackson (1981) : revue citée sous son nom de l’époque, *Journal of Occupational Behaviour* (aujourd’hui *Journal of Organizational Behavior*).
- Piste 7 (21.12.2026, validé par Pauline) : l’affirmation « de façon constante » est remplacée, car Mijakoski et al. (2022) jugent l’effet du soutien des collègues non constant dans le temps et les preuves faibles. Marcionetti & Castelli (2023, Tessin, 676 enseignants) : lien indirect, par la charge de travail perçue. Passages lus dans les textes en accès libre ; notices vérifiées via Crossref.
- « Prud’homme et Bergeron » (`d-def`) n’a pas d’année : absent de la liste.
- *Résonances* (nov. 2024) : n° 3, p. 14–15 (notice r-libre TÉLUQ) ; volume ou année scolaire non vérifiés.
- Fiche E (Schürch et al., 2024) : sous-titre tronqué et liste d'auteurs non revérifiés (edudoc.ch refuse les lectures automatiques ; à contrôler dans un navigateur).
- CSPS, guide ontarien, Rodet, sous-titre de la fiche E : en attente, Pauline demande à un collègue (15.12.2026). Ne pas chercher à les compléter d'ici là.
- 21.12.2026, demande de Pauline : ces quatre sources, et « Prud’homme et Bergeron » (`d-def`), sont signalées en bas de page seulement (section « Références à compléter » de la page Références, mention `.acomp` sur chaque fiche concernée ; plus rien sur l’accueil, demande de Pauline du même jour). Tout vient de la liste `ACOMP` de `index.html` : retirer une entrée dès que la source est complète ; liste vide, tout disparaît.
- Contrôles dans les textes intégraux (Gaudreau & Nadeau, Blaya et al., Pelgrims) : en suspens, notés par Pauline (21.12.2026).
- CSPS (2018), cité dans `c-suisse` : absent de la liste. Probablement le dossier CSPS « Différenciation pédagogique et compensation des désavantages » (oct. 2018, mis à jour en déc. 2024, edudoc record 132786), auteurs non vérifiés.
- Guide ontarien : non identifié avec certitude (« À l'écoute de chaque élève grâce à la différenciation pédagogique » ou « L'apprentissage pour tous », 2013). Absent de la liste ; à préciser d'après la source de la synthèse.
- Rodet (`d-retro`) : auteur, année et titre inconnus ; ne figure pas dans la synthèse du GT. Absent de la liste.
- Hessels & Hessels-Schlatter (2010) : ouvrage collectif cité en entier (Peter Lang, DOI 10.3726/978-3-0352-0000-3) ; la synthèse vise aussi le chap. 7 (Hessels-Schlatter, « Les jeux comme outils d'intervention métacognitive », p. 99 et suiv.). Le site de l'éditeur mentionne une 2e édition (2013).
- Blaya et al. (2011) : Crossref date la mise en ligne de 2012 ; le numéro est celui de l'automne 2011. Les « cinq facteurs » et l'étiquette de « mauvais élève » (`c-etiquette`) n'ont pas été contrôlés dans le texte intégral.
- Pelgrims (2019) : le « contrat implicite d'assistance » (`c-assist`) n'a pas été contrôlé dans le texte intégral.
- Typographie : les titres français de la liste ont une espace fine insécable avant `:` et `?` ; les titres anglais suivent l'usage anglais.

## GitHub

- Compte `7nel`. Dépôt public `7nel/siteGC` créé par Pauline le 15.12.2026, branche `main`, remote `origin` en HTTPS, publié par GitHub Pages depuis `main` (racine). **Ne jamais `git push` sans l'accord explicite de Pauline**, ne jamais forcer un push ni réécrire l'historique.
- Commits petits, messages en français à l'impératif.
- Tout ce qui est poussé est public : jamais de nom d'élève ni de collègue, ni de donnée personnelle, dans le code, les PDF ou les messages de commit.
- Critique n° 5 (16.12.2026, 29/40), corrections demandées par Pauline (tout, P1 à P3) :
  - Page de situation : « Pas à pas » (sans le nom du protocole), puis la phrase « À dire » et la vigilance du protocole, puis le lien « Le protocole complet : … » ; le protocole ne figure plus dans « Les autres fiches, dans l’ordre ».
  - Sommaire replié sous 903 px (colonnes empilées) : le titre de colonne devient un bouton `.colt` (fermé par défaut), pour que « J’ai une situation » soit à portée sur téléphone.
  - Recherche : au-dessus de 860 px, les résultats s’affichent par-dessus le contenu sous le champ (sans ombre) et se ferment par un clic ailleurs ; Entrée ouvre le premier résultat, Échap vide le champ, flèches haut et bas pour parcourir.
  - Menu : « Situation » est un lien direct quand le menu est réduit aux titres ; plus d’ombre sous la liste déroulante ; dans le menu du téléphone, libellés à gauche et liens alignés à droite.
  - Page d’outil sur téléphone : « Imprimer le PDF » masqué (le bouton vert « PDF » suffit).
  - Le compte de la catégorie « Posture de leader » n’inclut plus « Notre point de départ » (9 pistes, plus 10).
  - Laissés tels quels : l’écart entre « Postures » et « Les pistes » (effet voulu de la sous-grille), le lien « Posture de leader » du menu vers `pi0`, les tailles hors échelle (17, 19, 23 px).
- Pistes (16.12.2026, demande de Pauline) : sous le titre, un statut public (`pub` : Dispositif existant, Projet, Projet à tester, Proposition à valider) ; le statut interne du GT (`st`, avec ses notes de travail) reste dans les données mais ne s’affiche plus. Doublons retirés : « Ce qu’elle apporte » ne répète plus la phrase-clé (pistes 1 et 9), et la note d’origine de la piste 9 ne redit plus « À valider en GT ».
- Suites de la critique n° 5 (16.12.2026, demandes de Pauline) :
  - Accueil allégé : section « Ressources » (`#tocD`) retirée ; « Veille » passe dans le menu (Approfondir) ; la colonne « Références » du pied de page est retirée (le pied de page garde « Le GT », en `h2`, et la ligne des sources).
  - Le menu reste visible sur les pages (l’en-tête perd alors titre et recherche) ; `markMenu()` marque la rubrique en cours (`aria-current="page"`, souligné épais ; en mode titres, le titre du groupe est souligné).
  - Champ de recherche blanc dans les deux thèmes.
  - Sommaire : « Notre point de départ » porte « à lire d’abord » à droite ; liens `.tg` d’au moins 24 px de haut.
- Vitrine du GT (21.12.2026, but principal donné par Pauline : faire découvrir et comprendre le travail aux collègues qui n’étaient pas dans le groupe) :
  - Accueil : présentation « Le travail de notre groupe » (`.pres`) avant les deux colonnes, avec un lien vers la page `gt` « Notre travail » (aussi dans Approfondir et le pied de page). L’histoire du GT vient du message de Pauline du 21.12.2026 ; ne rien y ajouter sans elle.
  - Statut de chaque piste en pastille (`pst()`, classes `.s-existe`, `.s-test`, `.s-projet`, `.s-valider`) : un rond dont la forme change, seul sur la ligne (le mot reste lu par les lecteurs d’écran), avec une légende unique sous la liste (`pstLeg()`, demande de Pauline). Exception demandée par Pauline à la règle « pas de pastilles » de `DESIGN.md`. Le texte vient du champ `pub`.
  - « Trois fiches à découvrir » sur l’accueil (`UNE`) : choix provisoire de Claude, à décider par le GT.
  - « On a besoin de vous » (`VOL`, encadré vert `.vol`) : pistes 2 et 3, et bas de la page « Notre travail » (piste 7 à part depuis le 23.12.2026, voir plus bas). Contact : « un membre du GT », jamais de nom ni d’adresse (site public). Un formulaire Forms réservé à l’école pourra remplacer cette phrase (`CONTACT`).
  - Outils triés par colonne (21.12.2026, validé par Pauline) : `outils-equipe` (14, colonne Posture de leader, dont 1.A, 1.B et 1.C) et `outils-classe` (5 : 4.A, 4.B, 9.A, 9.B, auto-observation), liste `CLASSE`. Remplace le regroupement de la critique n° 6. La famille `outils` complète reste accessible par la recherche et le fil d’Ariane. Nouvel outil pour la classe : ajouter son id à `CLASSE`.

## Fidélité aux documents du GT (23.12.2026, corrections demandées par Pauline)

- Six postures d’étayage : statut `tr` (description issue de la littérature ; « Quand », « Comment » et « Vigilance » transposés par le sous-groupe, selon les précautions de l’outil 1.B). Les autres fiches de la famille gardent `lit`.
- `c-suisse` : ligne « Aménagements / compensation des désavantages », décision officielle « Oui, pour la compensation », diagnostic « d’un professionnel accrédité » (synthèse, §3).
- `pr-gradue`, niveau 4 : garder la condition « si le comportement persiste » (outil 4.A).
- Piste 7 : le statut affiché reste « Projet » (décision de Pauline). Pas d’appel à se proposer : « Pour cette piste, il faudra rechercher des volontaires. » (`VOLPLUS`).
