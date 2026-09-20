**Français · [English](Limitations)**

# Limites

RSRebase copie des jeux de RomStation vers une autre arborescence. Cette page dit ce qu'il ne fait pas, pour éviter les mauvaises surprises une fois la carte dans la console.

---

## Les sauvegardes de jeu ne sont pas transférées

RSRebase ne lit, ne copie et ne convertit aucune sauvegarde faite dans RomStation : ni les sauvegardes de jeu (cartes mémoire, piles de cartouche), ni les états sauvegardés (*save states*).

Sur la console, un jeu copié démarre donc sans sauvegarde. Les sauvegardes restent dans RomStation, où elles continuent de fonctionner.

| | |
|---|---|
| **Pourquoi** | Chaque émulateur range ses sauvegardes à sa manière, et un fichier écrit par un émulateur n'est pas toujours lisible par un autre. Un état sauvegardé, en particulier, ne vaut que pour l'émulateur et la version qui l'ont créé |
| **Les reporter à la main** | C'est parfois possible quand l'émulateur de la console lit le même format. RSRebase ne s'en occupe pas et ne garantit rien : garder une copie des fichiers d'origine avant tout essai |
| **Sauvegardes faites sur la console** | RSRebase n'y touche pas non plus. Il n'efface rien sur la destination |

> À ne pas confondre avec l'option **Sauvegarder le fichier existant** de la fenêtre de rebase : elle garde une copie du fichier de métadonnées (`gamelist.xml`…) avant de le compléter, et n'a aucun rapport avec les sauvegardes de jeu.

---

## Les BIOS et les émulateurs ne sont pas copiés

RSRebase copie les jeux, leurs jaquettes et leurs métadonnées. Les BIOS qu'attendent certains systèmes (Playstation, Neo-Geo, Dreamcast, Mega-CD…) sont à installer sur la console selon la documentation de son système. Les émulateurs de RomStation ne sont pas copiés non plus.

---

## RSRebase copie, et ne supprime jamais rien

La bibliothèque RomStation n'est jamais modifiée, et rien n'est effacé sur la destination. Conséquences :

- Un jeu décoché lors d'un second rebase reste sur la carte. Pour l'enlever, le supprimer à la main
- Un jeu dont le nom ou le rangement a changé est copié de nouveau, et l'ancienne copie reste en place. C'est le cas, en venant de la 1.2.0, des jeux à plusieurs fichiers, des romsets arcade et des jeux au même titre, et de tout changement du réglage **Dossier masqué** d'une architecture
- RSRebase ne synchronise pas deux dossiers : il ajoute ce qui manque

---

## Archives

- Seules les archives **zip** sont inspectées et extraites. Un jeu livré en 7z ou en rar est copié tel quel, sans extraction ni conversion
- Une archive qui contient plusieurs images disque `.bin` sans fichier `.cue` est extraite telle quelle : RSRebase n'écrit un `.cue` que pour une image disque livrée seule

---

## Conversion par outil externe

- RSRebase ne fournit aucun outil de conversion : l'exécutable de chaque outil est à indiquer, voir [Outils externes](Outils-externes)
- Un jeu Dreamcast livré en **`.cdi`** n'est pas converti en CHD : chdman ne lit pas ce format. Le `.cdi` est copié ou extrait tel quel, et Flycast le lit
- Une seule conversion a lieu à la fois. **Pause** suspend les copies, pas un outil déjà lancé : il termine son fichier
- Les romsets (**Nom d'origine**) et les jeux en dossier (DOS, Windows) ne sont jamais convertis

---

## Architectures cibles

- Les tests sur console ont été faits sur une **Anbernic RG353V sous dArkOS**. Les autres architectures par défaut suivent la documentation de chaque système et n'ont pas toutes été essayées sur un appareil, *Onion / Miyoo Mini* et *Cocoon* en particulier. Un retour se fait par une [issue](https://github.com/Letalys/RomStationRebase/issues/new/choose), modèle **Retour sur une console ou un frontend**
- Une architecture écrit **un seul format de métadonnées**. Pour deux frontends sur la même carte, faire deux rebases avec deux architectures
- Avec *ES-DE* et *Cocoon*, jaquettes et métadonnées sortent dans un dossier `ES-DE` à la racine de la destination, à fusionner à la main avec celui de l'appareil
- Le **dossier masqué** (une seule entrée par jeu dans EmulationStation) n'est activé que pour *ArkOS / dArkOS*. Les frontends qui affichent les fichiers cachés, ES-DE par défaut, n'en tirent aucun bénéfice

---

## Métadonnées

Titres, descriptions, genres et dates viennent de la base de RomStation. RSRebase ne va rien chercher sur Internet : un jeu sans description dans RomStation n'en aura pas sur la console.
