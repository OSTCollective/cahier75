# Cahier 75

Imposeur de PDF pour fanzines et livres, en un seul fichier HTML qui fonctionne hors ligne.
Il vérifie le PDF, place les pages sur les feuilles et guide l'impression, le pliage et la reliure.
Il a été conçu pour l'atelier de l'ESA Le 75 (Bruxelles).

**Version courante : v4.0** (16/12/2026). Notes de version : [`CHANGELOG.md`](CHANGELOG.md).

## Télécharger

- **Archive** : page [Releases](https://github.com/OSTCollective/cahier75/releases/latest), fichier `Cahier75_v4.0.zip`. Il contient l'outil, un LISEZMOI et la licence.
- **Fichier seul** : ouvre [`Cahier75.html`](Cahier75.html), puis « Download raw file ».

Contrôle d'intégrité : [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Utiliser

1. Ouvre `Cahier75.html` dans Chrome, Brave ou Edge. Rien à installer.
2. Choisis Fanzine ou Édition, puis dépose un PDF exporté en pages (pas en planches).
3. Suis les 7 étapes. Imprime la feuille d'essai, vérifie-la, puis lance la série.

Le PDF reste sur l'ordinateur. La seule requête réseau lit [`VERSION.txt`](VERSION.txt) pour signaler une version plus récente.

## Ce que fait l'outil

| | |
|---|---|
| Formes | Édition : cahier agrafé, couture 3 ou 5 trous, reliure japonaise, plusieurs cahiers, couverture sur papier à part. Fanzine : cahier, mini-zine, leporello, méandre. |
| Contrôles | Format et zone de coupe des pages, fond perdu, textes près de la coupe ou du pli, définition des images, profils couleur, petits textes en quatre encres, filets fins, annotations. |
| Sorties | PDF imposé, feuille d'essai à part, rapport `.txt` des points à vérifier. |
| Aides | Gestes InDesign et Acrobat avec les noms de menus, en texte ou en dessin. Consignes pour les autres logiciels. |

## Limites connues

- Réglé pour la Xerox AltaLink de l'école : bord non imprimé, bac 5, noms des réglages. Sur une autre imprimante, l'imposition reste juste, mais vérifie les marges et le recto verso sur l'essai.
- Leporello et méandre : pas encore validés sur papier.
- Safari : pas testé avec la v4.0.
- Les fonds de couleur au bord ne sont pas contrôlés : vérifie-les sur l'essai.

## Structure du dépôt

```
Cahier75.html      version courante
VERSION.txt        numéro lu par l'outil
CHANGELOG.md       notes de version
SHA256SUMS.txt     empreintes de tous les fichiers HTML
LICENCE.txt        PolyForm Noncommercial 1.0.0 (archives : MIT)
archives/          versions précédentes, des prototypes à la v3.5.2
telechargements/   lot des versions jusqu'à la v3.5
```

## Licence

**Fais-en ce que tu veux : utilise-le, modifie-le, partage-le. Une seule limite : pas d'usage commercial.**
Depuis la v4.0, le code est sous [PolyForm Noncommercial 1.0.0](LICENCE.txt). Les versions d'`archives/` restent sous MIT.
Les bibliothèques intégrées gardent leur licence : pdf-lib, pako et tslib (MIT, Zlib, 0BSD), pdf.js (Apache 2.0).

## Crédits

- Conception : Benoît Lorent, ESA Le 75.
- Code écrit avec l'assistance de Claude (Anthropic) ; relectures avec ChatGPT et Codex (OpenAI).
- Corinne Clarysse et Nicolas Belayew (Printlab de Saint-Luc) : leur « Outil d'imposition simple » a inspiré la chasse et l'exemple de 8 pages. Les idées sont reprises, pas le code.
- [Mathieu Lecouturier](https://lecouturier.be/) : retours sur l'ergonomie et les objectifs du projet.

## Contact

Bug, idée, version modifiée : benoit.lorent@le75.be · benoit@ostcollective.org.
Dans l'outil, le bouton « Un souci ou une idée ? » prépare un fichier de retour à joindre.
