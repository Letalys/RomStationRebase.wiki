**Français · [English](Target-architectures)**

# Architectures cibles

Une **architecture cible préconfigurée** décrit une cible : le nom du dossier de chaque système, ce que son émulateur sait lire, où vont les jaquettes et quel fichier de métadonnées elle attend. On la choisit dans la fenêtre de rebase, et RSRebase range les jeux en conséquence.

---

## Les huit architectures par défaut

| Architecture | Pour | Métadonnées | Jaquettes |
|---|---|---|---|
| **ArkOS / dArkOS** (sélectionnée par défaut) | Consoles Anbernic et clones sous ArkOS ou dArkOS | `gamelist.xml` dans chaque dossier système | `images\<jeu>-image.png` |
| **RetroArch / Lakka** | RetroArch seul ou Lakka | Aucune | Non copiées par défaut |
| **Batocera / Knulli** | Batocera, Knulli et dérivés | `gamelist.xml` dans chaque dossier système | `images\<jeu>-image.png` |
| **EmulationStation / RetroPie** | EmulationStation d'origine et RetroPie | `gamelist.xml` dans chaque dossier système | `images\<jeu>-image.png` |
| **ES-DE** | ES-DE sur PC ou Android | `ES-DE\gamelists\<système>\gamelist.xml` | `ES-DE\downloaded_media\<système>\covers` |
| **Cocoon (Android)** | Frontend Cocoon | Disposition ES-DE, que Cocoon sait importer | Disposition ES-DE |
| **Onion / Miyoo Mini** | Onion OS sur Miyoo Mini et Mini Plus | `miyoogamelist.xml` | `Imgs`, 250 × 360 |
| **Anbernic OS stock** | Firmware d'origine des RG35XX et RG40XX | Aucune | `Imgs`, 300 × 300 |

L'architecture ArkOS / dArkOS a été validée sur une Anbernic RG353V sous dArkOS. Les autres suivent la documentation de chaque cible et n'ont pas toutes été essayées sur appareil : un retour par la création d'un [ticket](https://github.com/Letalys/RomStationRebase/issues) est bienvenu.

> **ES-DE et Cocoon** : ES-DE ignore un `gamelist.xml` posé parmi les jeux. RSRebase écrit donc métadonnées et jaquettes dans un dossier `ES-DE` à la racine de la destination. Ce dossier est à fusionner avec le dossier `ES-DE` de l'appareil.

---

## L'éditeur d'architectures

<div align="center">
  <img alt="Éditeur d'architectures" src="images/03-architectures.png" />
</div>

L'éditeur s'ouvre par **Gérer les architectures…** dans la fenêtre de rebase, ou par **Modifier les architectures préconfigurées…** dans les Paramètres.

La liste de gauche réunit toutes les architectures. Une architecture par défaut se modifie comme les autres. Un badge **Personnalisée** signale celles que vous avez créées, un point celles qui ont des changements non enregistrés.

| Bouton | Effet |
|---|---|
| **Ajouter** | Crée une architecture vide |
| **Dupliquer** | Copie l'architecture affichée, pour partir d'une base proche de sa cible |
| **Supprimer** | Supprime l'architecture et son fichier, architecture par défaut comprise |
| **Restaurer les architectures par défaut** | Remet les huit architectures par défaut dans leur état d'origine. Les architectures personnalisées ne sont pas touchées |
| **Ouvrir le dossier des architectures** | Ouvre `%LOCALAPPDATA%\RomStationRebase\architectures` |
| **Enregistrer** | Écrit toutes les architectures modifiées |

### Général

**Libellé** et **Description** apparaissent dans la fenêtre de rebase. L'**Identifiant** nomme le fichier de l'architecture.

**Dossier masqué pour les jeux à plusieurs fichiers** : EmulationStation liste tout fichier dont il connaît l'extension. Un jeu à trois disques y apparaît donc quatre fois (le M3U et ses trois disques), et un jeu extrait en CUE et BIN y apparaît comme un dossier à ouvrir. Avec cette option, les fichiers du jeu vont dans un dossier au nom précédé d'un point, que EmulationStation ignore, et un M3U à la racine du système lance le jeu : une seule entrée par jeu.

- L'option n'agit que sur les systèmes marqués **M3U**
- Elle est activée pour ArkOS / dArkOS, où elle a été vérifiée, changement de disque compris
- ES-DE affiche les fichiers cachés par défaut : l'option n'y sert à rien, et Cocoon reprend la disposition ES-DE
- Sur la cible, l'option d'EmulationStation qui affiche les fichiers cachés doit rester désactivée

### Jaquettes

| Champ | Rôle |
|---|---|
| **Copier les jaquettes par défaut** | Valeur de départ de l'interrupteur de la fenêtre de rebase |
| **Dossier** | Dossier des jaquettes, relatif au dossier du système. S'il contient le marqueur `{system}`, il part de la racine de la destination : `ES-DE/downloaded_media/{system}/covers` |
| **Suffixe** | Ajouté au nom du jeu : `-image` donne `Alundra-image.png` |
| **Largeur max**, **Hauteur max** | Taille maximale en pixels. `0` garde la taille d'origine |

### Métadonnées

| Fichier de métadonnées | Écrit | Lu par |
|---|---|---|
| EmulationStation (`gamelist.xml`) | Dans chaque dossier système | ArkOS, dArkOS, RetroPie, Batocera, Knulli |
| ES-DE / Cocoon (`gamelist.xml`) | Dans `ES-DE/gamelists`, à la racine de la destination | ES-DE, import de Cocoon |
| Onion / Spruce (`miyoogamelist.xml`) | Dans chaque dossier système | Onion, Spruce |
| Pegasus (`metadata.pegasus.txt`) | Dans chaque dossier système | Pegasus |
| Logiqx (`.dat`) | Dans chaque dossier système | Daijisho, gestionnaires de ROMs |
| Aucun | Rien | |

**Généré par défaut** est la valeur de départ de l'interrupteur de la fenêtre de rebase.

### Systèmes

Une ligne par système RomStation que la cible sait recevoir. **Un système absent de la table est ignoré pendant le rebase.**

<div align="center">
  <img alt="Table des systèmes triée par nom" src="images/03b-architectures-tri.png" />
</div>

Sur cette capture, la ligne Dreamcast a reçu une conversion vers CHD. Aucune architecture par défaut n'en active : elle se choisit ici, système par système, ou jeu par jeu dans la fenêtre de rebase.

| Colonne | Rôle |
|---|---|
| **Système RomStation** | Le système, avec son icône. La liste ne propose que les systèmes pas encore paramétrés. Un clic sur l'en-tête trie par nom, un deuxième inverse l'ordre, un troisième revient à l'ordre du fichier |
| **Dossier cible** | Le nom du dossier sur la destination : `psx`, `snes`, `PS`… |
| **Nom d'origine** | Romset : l'archive garde son nom, n'est jamais extraite et n'a pas de M3U. À activer pour l'arcade, la Neo-Geo, Naomi, Atomiswave |
| **M3U** | L'émulateur de la cible lit les playlists : les disques d'un jeu sont réunis dans un `.m3u` |
| **Extraction** | L'émulateur de la cible ne lit pas les archives de ce système : le jeu est extrait |
| **Conversion** | L'[outil externe](Outils-externes) qui convertit les jeux de ce système, ou *Aucune* |

**Ajouter un système** crée une ligne. Le bouton en bout de ligne la retire.

> Un M3U ne peut pas désigner des fichiers zip. Un système marqué **M3U** doit aussi être marqué **Extraction**, ou converti.

---

## Créer sa propre architecture

1. Ouvrir l'éditeur et sélectionner l'architecture la plus proche de sa cible
2. **Dupliquer**, puis donner un libellé
3. Adapter les dossiers cibles, retirer les systèmes inutiles, régler jaquettes et métadonnées
4. **Enregistrer**

L'architecture apparaît aussitôt dans la fenêtre de rebase. Ce mécanisme sert aussi à réorganiser sa bibliothèque selon ses propres conventions, vers un NAS ou un disque de sauvegarde.

---

## Les fichiers

Toutes les architectures vivent dans `%LOCALAPPDATA%\RomStationRebase\architectures\` :

| Fichier | Rôle |
|---|---|
| `index.json` | La liste des architectures et leurs paramètres généraux |
| `<identifiant>.json` | La table des systèmes d'une architecture |

L'éditeur suffit à tout régler. Pour qui préfère un éditeur de texte, une ligne de la table des systèmes s'écrit ainsi :

```json
{ "romStationSystem": "Dreamcast", "targetFolder": "dreamcast", "m3u": true, "extract": true, "transform": "chdman_createcd_default" }
```

| Champ | Rôle |
|---|---|
| `romStationSystem` | Nom exact du système dans RomStation |
| `targetFolder` | Dossier sur la destination |
| `keepFileName` | Romset : nom d'origine conservé |
| `m3u` | Playlists lues par l'émulateur |
| `extract` | Archives à extraire |
| `transform` | Identifiant de l'outil externe de conversion |

---

## Noms des systèmes RomStation

| Système RomStation | Exemples de dossiers cibles |
|---|---|
| `Playstation` | `psx`, `PS` |
| `Playstation 2` | `ps2` |
| `Playstation 3` | `ps3` |
| `PSP` | `psp`, `PSP` |
| `Nintendo DS` | `nds`, `NDS` |
| `Nintendo 3DS` | `3ds`, `n3ds` |
| `Nintendo 64` | `n64`, `N64` |
| `GameBoy` | `gb`, `GB` |
| `GameBoy Color` | `gbc`, `GBC` |
| `GameBoy Advance` | `gba`, `GBA` |
| `GameCube` | `gc`, `gamecube` |
| `Wii` | `wii` |
| `Wii U` | `wiiu` |
| `NES` | `nes`, `FC` |
| `Super Nintendo` | `snes`, `SFC` |
| `Megadrive` | `megadrive`, `genesis`, `MD` |
| `Mega-CD` | `segacd` |
| `Saturn` | `saturn` |
| `32X` | `sega32x` |
| `Game Gear` | `gamegear`, `GG` |
| `Master System` | `mastersystem`, `MS` |
| `Neo-Geo` | `neogeo`, `NEOGEO` |
| `Neo-Geo CD` | `neogeocd` |
| `Arcade` | `arcade`, `fbneo`, `mame` |
| `Dreamcast` | `dreamcast`, `DC` |
| `PC Engine` | `pcengine`, `tg16` |
| `PC Engine CD` | `pcenginecd`, `tg-cd` |
| `Nintendo Switch` | `switch` |
| `DOS` | `dos` |
| `Windows` | `windows` |
| `Naomi` | `naomi` |
| `Atomiswave` | `atomiswave` |
| `Model 2` | `model2` |
| `Model 3` | `model3` |
