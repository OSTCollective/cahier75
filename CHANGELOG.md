# Changelog

Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/). Numérotation : `majeure.mineure.correctif`.
La version courante est toujours `Cahier75.html` à la racine ; les précédentes sont dans [`archives/`](archives/).

## [4.0] · 2026-12-16

Refonte de l'interface. Le moteur d'imposition est repris de la v3.9.1 ; ses sorties sont vérifiées sur le même banc.

### Ajouté
- Parcours unique en 7 étapes, en fanzine comme en édition : Ton PDF, Ton livre (ou Ta forme), Ton papier, Vérifie, Télécharge, Essai, Imprime. Une étape ouverte à la fois ; les étapes faites restent cliquables dans le bandeau.
- Contrôles bloquants au dépôt :
  - `UserUnit` différent de 1 ;
  - zone de coupe (`TrimBox`) hors de la page ;
  - pages couchées ;
  - pages plus grandes que la page 1 (tolérance 0,5 pt) ;
  - fond perdu incomplet.

  « PDF déjà imposé » et « PDF vide » demandent une confirmation.
- Feuille d'essai téléchargée à part dès qu'il y a plusieurs feuilles (sauf mini-zine).
- Noms de fichiers distincts : `_ESSAI_feuilleN`, `_LIVRE`, et `_v2_` après un changement de réglage.
- Étape « Premier livre » : pages restant à imprimer après l'essai, recalculées selon le nombre d'exemplaires.
- Fanzine : leporello recto verso (8 et 16 pages), méandre (8, 12 et 16 pages). Fiche « Créer ton document InDesign » pour chaque forme.
- Fenêtres d'InDesign, d'Acrobat, de Bridge et de Photoshop dessinées d'après des captures, gestes numérotés. Vue Texte ou Visuel, une seule à la fois.
- Sélecteur InDesign / Autre logiciel dans chaque aide.
- Bouton « Un souci ou une idée ? » : enregistre un fichier de retour local (étape, réglages, capture). Rien n'est envoyé.
- Vérification de version via [`VERSION.txt`](VERSION.txt). C'est la seule requête réseau ; le PDF ne quitte jamais l'ordinateur.

### Modifié
- « Vérifie » : points numérotés, avec les mêmes numéros dans la liste, sur le tapis, sur les pages et dans le rapport `.txt`. Quatre niveaux, chacun signalé par un mot et une forme.
- Définition des images : l'aide renvoie aux **PPP effectifs** d'InDesign (Informations sur le lien). Chaque image signalée a une action chiffrée.
- Impression et reliure : un geste en gras par étape, les détails en liste. Couture japonaise et point de livret découpés en gestes.
- Aides et dépannage : une phrase par ligne, consigne mise en avant, symptôme en titre.
- Bords : le côté du pli suit la place de la page dans le livre ; 15 mm au dos en reliure japonaise.
- Corps de texte : seuls les textes visibles d'au moins 0,5 pt sont mesurés.
- Le champ `Producer` du PDF d'origine est conservé.
- Licence : PolyForm Noncommercial 1.0.0. Les versions d'`archives/` restent sous MIT.

### Corrigé
- « Modifier » sur une étape terminée ouvrait une étape vide.
- Reliure japonaise : l'outil parlait d'agrafes et posait une question de couverture à un seul choix.
- Tiroirs du tapis illisibles (texte blanc sur fond blanc).
- « Autre logiciel » affichait encore les gestes et dessins InDesign.
- La page choisie clignotait sur le tapis.
- Un double-clic sur « Continuer » sautait une étape.
- Annotations et champs de formulaire : la consigne dit d'aplatir sur une copie ; réexporter ne suffit pas.

### Vérification
- 30 tests automatiques. Ils couvrent :
  - l'imposition ;
  - les scénarios d'interface ;
  - 32 PDF pièges ;
  - la comparaison essai / tirage face par face ;
  - un PDF réel de 84 pages.
- 12 parcours élève complets (étapes 1 à 7), Chrome, 1280 × 800.
- Relecture indépendante (Codex, OpenAI) de la version de 7 h 45.
- Non vérifié : Safari ; tirage papier du leporello et du méandre.

## [3.9.1] · 2026-12-14

Version de secours du workshop ; base de la refonte v4.0.

### Modifié
- Fanzine : l'essai se valide par la question « Ton essai est bon ? ». La série passe à l'étape suivante.
- Un réglage bloquant remet l'essai à zéro.
- Ordre des étapes et textes d'état revus.

## [3.9] · 2026-12-14

### Modifié
- Textes réécrits en trois lots, relus par Codex ligne par ligne. Le vocabulaire est fixé : page, page du PDF à imprimer, feuille.
- Les réglages de l'essai n'apparaissent qu'après le téléchargement. L'essai se replie une fois validé.
- « Pli, coupe, décalage vers le pli » rangé dans un tiroir sous le tapis. En-tête sur une ligne après le dépôt.
- Fabrication des fanzines à cases placée après le téléchargement.

## [3.8.1] · 2026-12-14

### Corrigé
- Corrections de la v3.8 relevées à la relecture. Base de l'inventaire des textes de la v3.9.

## [3.8] · 2026-12-14

### Ajouté
- Modèle unique des constats : identifiant, nom, gravité, pages et action. La carte, le groupe couleur et le rapport `.txt` en sont tirés.
- Fenêtre Imprimer d'Acrobat dessinée, visible avec le texte et agrandissable. Un geste par ligne.
- Contrôle couleur dès le dépôt, sans case à cocher.

### Modifié
- Un livre complet est vérifié avant la série. Avec une couverture à part, l'essai intérieur compte dans le premier livre.
- Le nom du fichier change avec l'imposition.
- Textes réduits d'environ 20 %.

## [3.7] · 2026-12-13

Le fichier archivé affiche encore « v3.6 » dans son pied de page.

### Modifié
- Plus de « prêt » au dépôt : le titre devient « Vérifie ton livre ». « Ton essai est bon » arrive après les trois réponses « oui ».
- Polices standard sans largeurs : le bord est jugé sur le premier signe de la ligne, et l'essai demande de vérifier les fins de ligne.
- Papier long (plus de 483,5 mm) : une face à la fois, couverture comprise.
- Mini-zine avec affiche au dos : l'essai porte sur les pages 1 et 2.

## [3.6] · 2026-12-13

### Ajouté
- Couleurs : profils lus dans le PDF, niveaux avec un mot et un fond, lecture facultative du dossier Links.
- Détection d'une image RVB qui paraît grise.
- Reconnaissance d'un PDF/X (intention GTS_PDFX et numéro de version).

### Modifié
- Agrafes : un seul type à l'école ; textes revus.
- Reliure japonaise : sans pli, feuillets comptés, moitié vide traitée comme une chute, noms de fichiers GAUCHE et DROITE.

### Corrigé
- Des choix masqués restaient visibles (`display:contents` l'emportait sur `[hidden]`).

## [3.5.2] · 2026-12-12

### Ajouté
- Bouton « Un souci ? Dis-le » : un retour en un fichier, sans Internet.
- Plusieurs cahiers : étapes de couture ou de collage.

### Modifié
- Couleurs : « voir les N pages » pour chaque réglage. La pastille n'est verte que si les couleurs ont été vérifiées et sont bonnes.
- Un seul cahier agrafé est déconseillé au-delà de 40 pages en 80 g, 24 en 120 g et 20 en 160 g (les deux derniers estimés).
- Textes plus courts sous le tapis. Le cadenas de l'essai devient un bouton de téléchargement.

### Corrigé
- Fenêtre de vérification : les flèches restent affichées ; le titre nomme la page affichée.

## [3.5.1] · 2026-12-12

### Ajouté
- Leporello : réglages InDesign pour créer le fichier.
- Réimpression d'une feuille : chaque face indique sa page dans le PDF à imprimer.

### Modifié
- Lisibilité : textes courts, une action par étape, aucun texte sous 16 px.
- Fenêtre de vérification : navigation d'un signalement au suivant.

### Corrigé
- Édition : la reliure à droite ou en haut ne changeait pas le PDF.

## Versions antérieures

Une note `CHANGEMENTS.md` accompagne chaque version archivée :
[v3.5](archives/v3.5/CHANGEMENTS.md) ·
[v3.4](archives/v3.4/CHANGEMENTS.md) ·
[v3.3](archives/v3.3/CHANGEMENTS.md) ·
[v3.2](archives/v3.2/CHANGEMENTS.md) ·
[v3.1](archives/v3.1/CHANGEMENTS.md) ·
[v3.0](archives/v3.0/CHANGEMENTS.md) ·
[v2](archives/v2/CHANGEMENTS.md) ·
[prototypes](archives/prototypes/CHANGEMENTS.md).

[4.0]: https://github.com/OSTCollective/cahier75/releases/tag/v4.0
[3.9.1]: archives/v3.9.1/
[3.9]: archives/v3.9/
[3.8.1]: archives/v3.8.1/
[3.8]: archives/v3.8/
[3.7]: archives/v3.7/
[3.6]: archives/v3.6/
[3.5.2]: archives/v3.5.2/
[3.5.1]: archives/v3.5.1/
