**Français · [English](Home-English)**

<img width="1280" height="283" alt="banner" src="https://github.com/user-attachments/assets/69d25abc-ff38-420d-b956-e3bb426eb029" />


# RomStation Rebase

RomStation Rebase (RSRebase) est un outil Windows qui copie des jeux depuis une bibliothèque RomStation vers une carte SD ou un dossier, rangés et nommés comme l'attend une console portable ou un frontend : ArkOS et dArkOS, RetroArch, Batocera, EmulationStation, ES-DE, Onion, Cocoon, firmware Anbernic d'origine.

> RomStation n'est jamais modifié. RSRebase travaille toujours sur des copies.

---

## Pourquoi RSRebase ?

RomStation range ses jeux dans une structure qui lui est propre, avec des noms de fichiers internes. Les frontends et les consoles portables attendent autre chose :

```
psx/Alundra.m3u
psx/.Alundra/…
snes/Secret of Mana.zip
snes/images/Secret of Mana-image.png
snes/gamelist.xml
```

Un dossier par système, des noms lisibles, des jeux extraits quand l'émulateur ne lit pas les archives, des jaquettes et un fichier de métadonnées là où la cible les cherche. RSRebase fait ce travail pour les jeux cochés, selon la cible choisie.

---

<div align="center">
  <img alt="Bibliothèque" src="images/01-bibliotheque.png" />
</div>

## Ce que fait RSRebase

- Parcourir la bibliothèque RomStation par console, titre ou lettre, et cocher les jeux à copier
- Copier vers la destination en suivant une **architecture cible préconfigurée** : noms de dossiers, extraction, playlists M3U, jaquettes et métadonnées
- Convertir les fichiers pendant la copie avec un **outil externe** (GDI vers CHD avec chdman, par exemple)
- Enregistrer une **présélection** : les jeux cochés et tous les paramètres du rebase dans un fichier `.rsrgp`
- Garder un **journal détaillé** de chaque rebase

> RSRebase copie les jeux, leurs jaquettes et leurs métadonnées. Il **ne transfère pas les sauvegardes** faites dans RomStation, et ne copie ni BIOS ni émulateur : voir [Limites](Limites).

## À propos de la version 1.3.0

- Elle a été co-écrite avec une IA : [Claude Code](https://claude.com/claude-code), modèle Claude Fable 5.1 d'Anthropic. 
- Les tests sur console ont été faits sur une **Anbernic RG353V sous dArkOS**. Les autres architectures cibles suivent la documentation de chaque système

## Pages du wiki

| Page | Contenu |
|---|---|
| [Prérequis](Prérequis) | Windows, RomStation installé et lancé une fois, espace disque, et ce qu'il faut selon l'usage |
| [Installation](Installation) | Téléchargement, premier lancement, mises à jour |
| [Utilisation](Utilisation) | La bibliothèque : filtres, sélection, fiche d'un jeu, paramètres |
| [Le rebase](Le-rebase) | La fenêtre de rebase, ses options, le tableau des jeux, le résultat sur la carte |
| [Architectures cibles](Architectures-cibles) | Les huit architectures par défaut, l'éditeur, les règles par système |
| [Outils externes](Outils-externes) | Convertir pendant la copie : chdman, DolphinTool, maxcso, ou son propre outil |
| [Présélections](Présélections) | Les fichiers `.rsrgp` : enregistrer, rouvrir, associer à RSRebase |
| [Journal du rebase](Journal-du-rebase) | Le fichier journal et sa fenêtre de suivi |
| [Limites](Limites) | Ce que RSRebase ne fait pas : sauvegardes de jeu, BIOS, suppression, formats d'archive |
| [Dépannage](Dépannage) | Les situations les plus courantes et leur solution |
| [Codes d'erreur](Codes-erreur) | Ce que veut dire chaque code `RSR-nnnn`, et quoi faire |

---
