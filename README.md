# Cahier 75 : imposeur de cahiers

Version 3.5, décembre 2026. ESA Le 75, Bruxelles.

Cahier 75 est un seul fichier HTML. Il transforme un PDF de pages (A5, A4…) en un PDF de feuilles prêtes à imprimer, à plier et à relier. On s'en sert pour un fanzine, un cahier, un livre d'artiste. Il contrôle le PDF, dit ce qui ne va pas et donne chaque fois la manipulation pour corriger dans InDesign ou Acrobat, avec les vrais noms de menus.

## Utiliser

1. Télécharge **`Imposeur_Manuel75_v3.5.html`**, puis ouvre-le dans un navigateur récent (Chrome, Firefox, Edge ; Safari pas encore testé).
2. Choisis « Fanzine » ou « Édition », puis dépose ton PDF.
3. Lis les contrôles, corrige si besoin, puis télécharge le PDF à imprimer.
4. Imprime d'abord la feuille d'essai que l'outil t'indique, puis le reste.

L'outil fonctionne hors ligne. Ton fichier reste sur ton ordinateur : rien n'est envoyé ni partagé, et il n'y a rien à installer.

Formes de fanzine :
- cahier plié ;
- mini-zine (8 pages, ou 9 avec une affiche au dos) ;
- leporello et méandre, encore *à l'essai sur papier*.

Les conseils d'impression sont écrits pour la Xerox AltaLink de l'école et pour Acrobat. Sur une autre machine, les principes restent vrais, mais les noms des menus changent.

## Versions

- Ce qui change : [`CHANGELOG.md`](CHANGELOG.md).
- Les versions précédentes : dossier [`archives/`](archives/), des prototypes v0 à la v3.4. Chaque fichier garde son nom d'origine.
- Les empreintes : [`SHA256SUMS.txt`](SHA256SUMS.txt).
- Tout d'un coup (toutes les versions, essais compris, et les notes détaillées) : [`telechargements/cahier75_versions_v3.5.zip`](telechargements/cahier75_versions_v3.5.zip).

## Code

Le code est lisible dans le fichier HTML lui-même. Les sources de développement et les tests seront publiés ici après les essais à l'atelier.

Code libre, licence MIT (voir [`LICENCE.txt`](LICENCE.txt)) : prends-le, modifie-le, fais-en ton outil, partage tes modifs. Les crédits des bibliothèques intégrées sont dans le fichier : pdf-lib, pako et tslib, sous licence MIT, Zlib ou 0BSD, et pdf.js, sous licence Apache 2.0.

## Crédits

- Conception et direction : Benoît Lorent, prof d'image numérique à l'ESA Le 75.
- Code écrit avec l'assistance de Claude (Anthropic), relectures avec ChatGPT et Codex (OpenAI).
- L'« Outil d'imposition simple » de Corinne Clarysse et Nicolas Belayew (Printlab de Saint-Luc) a inspiré la chasse feuille par feuille et l'exemple de 8 pages : les idées sont reprises, pas le code.

Un bug, une idée, une version améliorée ? benoit.lorent@le75.be · benoit@ostcollective.org
