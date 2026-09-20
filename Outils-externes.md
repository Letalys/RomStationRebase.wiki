**Français · [English](External-tools)**

# Outils externes

Certaines cibles préfèrent un autre format que celui de RomStation. L'exemple le plus courant : RomStation livre la Dreamcast en GDI, plusieurs fichiers par disque, quand un seul fichier CHD, plus petit, convient mieux à une console portable. RSRebase peut faire cette conversion pendant le rebase, en pilotant un outil externe.

> RSRebase ne fournit aucun de ces programmes : c'est à l'utilisateur d'indiquer l'exécutable de chaque outil. Les émulateurs installés par RomStation en contiennent déjà deux, chdman et DolphinTool : RSRebase les retrouve et propose leur emplacement, il reste à l'accepter.

---

## Les outils par défaut

| Outil | Convertit | Programme | Version minimale |
|---|---|---|---|
| **chdman : CD vers CHD** | `.gdi`, `.cue`, `.toc`, `.nrg` vers `.chd` (Dreamcast, Playstation, Saturn, Mega-CD…) | `chdman.exe` | MAME 0.230 |
| **chdman : DVD vers CHD** | `.iso` de DVD vers `.chd` (Playstation 2) | `chdman.exe` | MAME 0.255 |
| **chdman : PSP vers CHD** | `.iso` PSP vers `.chd`, avec la taille de bloc qu'exige PPSSPP | `chdman.exe` | MAME 0.255 |
| **maxcso : PSP vers CSO** | `.iso` PSP vers `.cso` | `maxcso.exe` | |
| **DolphinTool : GameCube et Wii vers RVZ** | `.iso`, `.gcm`, `.gcz`, `.wbfs` vers `.rvz` | `DolphinTool.exe` | |

Toutes ces conversions sont sans perte.

### Où trouver ces programmes

- **chdman** est fourni avec [MAME](https://www.mamedev.org/release.html)
- **DolphinTool** est fourni avec [Dolphin](https://dolphin-emu.org/download/)
- **maxcso** se télécharge sur [sa page GitHub](https://github.com/unknownbrackets/maxcso/releases)

Souvent, il n'y a rien à télécharger : **les émulateurs que RomStation installe contiennent déjà chdman (dans son MAME) et DolphinTool (dans son Dolphin)**. RSRebase lit leur emplacement dans la base de RomStation et le propose.

---

## Indiquer un exécutable

<div align="center">
  <img alt="Outils externes" src="images/04-outils-externes.png" />
</div>

La fenêtre s'ouvre par **Gérer les outils externes…**, depuis la fenêtre de rebase, l'éditeur d'architectures ou les Paramètres.

1. Sélectionner un outil dans la liste de gauche. Son état est **Prêt** ou **Exécutable à indiquer**
2. Si RSRebase a trouvé le programme, cliquer sur **Utiliser cet emplacement**. Sinon, **Parcourir…** et désigner le fichier `.exe`
3. **Tester** lance l'outil pour lire sa version. Le résultat affiche la version, ou signale une version trop ancienne
4. **Enregistrer**

Chaque outil a son propre emplacement, même quand plusieurs partagent le même programme : les trois outils chdman se règlent un par un.

Quand RomStation met à jour un émulateur, il change son dossier. RSRebase suit alors l'emplacement dans le nouveau dossier du même émulateur.

---

## Choisir ce qui est converti

**Par système, dans l'architecture.** La colonne **Conversion** de l'[éditeur d'architectures](Architectures-cibles) donne un outil à tous les jeux d'un système. Aucune architecture par défaut n'active de conversion : c'est un choix à faire.

**Par jeu, dans la fenêtre de rebase.** La colonne **Conversion** du tableau est pré-remplie par l'architecture et se modifie ligne par ligne. La liste ne propose que les outils dont l'exécutable est indiqué **et** qui savent lire le contenu du jeu. Sans outil utilisable, elle ne propose que *Aucune*.

L'interrupteur **Convertir avec les outils externes** de la carte Fichiers active ou coupe toutes les conversions du rebase. Quand un outil prévu par l'architecture n'a pas d'exécutable, un message rouge le dit, et les jeux concernés sont copiés sans conversion.

Un romset et un jeu en dossier (DOS, Windows) ne sont jamais convertis.

---

## Comment se passe une conversion

1. L'archive du jeu est extraite dans un dossier de travail sur le disque local : `%LOCALAPPDATA%\RomStationRebase\work`
2. L'outil y est lancé. Sa progression alimente la barre et le temps restant
3. Seul le fichier converti est copié sur la destination, sous le nom prévu pour le jeu
4. Le dossier de travail est vidé

Rien n'est écrit sur la destination tant que l'outil n'a pas réussi. Une seule conversion a lieu à la fois, pendant que les copies continuent. **Annuler** arrête l'outil et supprime son fichier partiel. Un outil qui n'écrit plus rien pendant trop longtemps est arrêté. Un échec de conversion n'est pas retenté.

Le M3U, les métadonnées, la jaquette et la détection des doublons désignent le fichier converti. Le [journal du rebase](Journal-du-rebase) garde la ligne de commande et ce que l'outil a écrit.

> Le disque local doit avoir la place du plus gros jeu à convertir, extrait. RSRebase le vérifie avant de démarrer.

### Cas particuliers

- **Dreamcast en `.cdi`** : chdman ne lit pas ce format. Le jeu est copié tel quel, et les émulateurs Dreamcast le lisent
- **CUE qui cite un BIN absent** : dans beaucoup d'archives de RomStation, le BIN a été renommé mais le CUE cite encore l'ancien nom. RSRebase corrige la ligne `FILE` avant de lancer l'outil
- **Playstation et fichier `.sbi`** : les jeux européens protégés par LibCrypt sont livrés avec un `.sbi`. Il est copié à côté du fichier converti, sous le même nom
- **Pause** : elle prend effet entre deux fichiers, pas au milieu d'une conversion

---

## Les paramètres avancés

**Afficher les paramètres avancés**, sous la carte Exécutable, déplie la description complète de l'outil : ce qu'il sait lire, sa ligne de commande, et la façon de suivre son travail. Pour un outil par défaut, il n'y a rien à y changer. C'est là que l'on décrit son propre outil, après **Ajouter** ou **Dupliquer**.

<div align="center">
  <img alt="Paramètres avancés d'un outil" src="images/04b-outils-avances.png" />
</div>

### Général

| Champ | Rôle |
|---|---|
| **Libellé** | Le nom affiché dans la liste, dans la colonne Conversion de l'éditeur d'architectures et dans celle de la fenêtre de rebase |
| **Description** | Une ligne qui dit ce que l'outil convertit |
| **Nom de l'exécutable** | Le nom du fichier seul, par exemple `chdman.exe`. RSRebase s'en sert pour retrouver le programme dans les émulateurs de RomStation. Le chemin complet se règle dans **Emplacement** |

### Conversion

| Champ | Rôle |
|---|---|
| **Extensions en entrée** | Les fichiers que l'outil sait lire, séparés par des espaces : `.gdi .cue .toc .nrg`. Pour un jeu livré en archive, c'est le fichier principal de l'archive qui doit porter l'une de ces extensions. Un jeu dont le contenu ne correspond pas ne propose pas cet outil |
| **Extension produite** | L'extension du fichier converti : `.chd`. C'est ce fichier que désignent ensuite le M3U, les métadonnées et la jaquette |
| **Arguments (un par ligne)** | La ligne de commande, un argument par ligne. Chaque ligne est passée telle quelle au programme, sans guillemets ni interpréteur de commandes : un nom de jeu contenant des espaces ou des caractères spéciaux ne pose pas de problème |

### Suivi

| Champ | Rôle |
|---|---|
| **Progression lue sur** | Le flux où l'outil écrit son avancement : sortie standard (`stdout`), sortie d'erreur (`stderr`), ou les deux. chdman écrit sur `stderr` |
| **Motif de progression** | Expression régulière dont le premier groupe capture un pourcentage. Pour chdman : `(\d+(?:\.\d+)?)% complete`. Sans motif, la barre de progression n'avance qu'à la fin de la conversion |
| **Codes de réussite** | Les codes de sortie qui signifient que tout s'est bien passé, séparés par des espaces. `0` le plus souvent |
| **Arguments de version (un par ligne)** | Ce que lance le bouton **Tester** pour faire parler l'outil : `-help`, `--version`… |
| **Motif de version** | Expression régulière dont le premier groupe capture le numéro de version dans ce que l'outil a répondu |
| **Version minimale** | Le test échoue en dessous de cette version, avec le code `RSR-4008`. Vide : aucune exigence |

Pendant un rebase, un outil qui n'écrit plus rien pendant trop longtemps est arrêté (`RSR-4006`), un code de sortie inattendu donne `RSR-4004`, et un outil qui se termine sans avoir produit son fichier donne `RSR-4005`. Voir les [codes d'erreur](Codes-erreur).

### Marqueurs des arguments

| Marqueur | Remplacé par |
|---|---|
| `{input}` | Le fichier à convertir |
| `{output}` | Le fichier à produire |
| `{inputDir}`, `{outputDir}` | Leurs dossiers |
| `{base}` | Le nom du fichier sans extension |
| `{threads}` | Le nombre de cœurs du processeur |

Exemple, la ligne de commande de *chdman : CD vers CHD*, visible sur la capture :

```
createcd
-i
{input}
-o
{output}
-f
```

Les outils vivent dans `%LOCALAPPDATA%\RomStationRebase\tools\`. **Restaurer les outils par défaut** remet les cinq outils d'origine dans leur état initial, sans toucher aux vôtres.
