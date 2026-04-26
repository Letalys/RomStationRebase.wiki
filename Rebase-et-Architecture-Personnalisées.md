# Créer ses propres architectures

RSRebase propose plusieurs architectures prédéfinies (RetroArch, EmulationStation, Anbernic OS stock), mais il est possible d'en créer de nouvelles ou de modifier les existantes pour s'adapter à n'importe quel setup.

> Aucun redémarrage de RSRebase n'est nécessaire après modification. Il suffit de fermer et rouvrir la fenêtre **Rebase vers…** pour que les changements soient pris en compte.

---

## Un système ouvert

Ce mécanisme va au-delà du simple transfert vers un appareil ou un frontend. Il est tout à fait possible de définir une architecture entièrement personnalisée pour réorganiser sa bibliothèque RomStation selon ses propres conventions — par exemple regrouper certaines consoles sous un même dossier, adopter une nomenclature maison, ou préparer une arborescence spécifique à un NAS ou un disque de sauvegarde.

RSRebase se comporte alors comme un outil de réorganisation de bibliothèque à usage général, sans être limité aux profils retrogaming classiques.

---

## Emplacement des fichiers

Les fichiers de configuration des architectures se trouvent dans le dossier d'installation de RSRebase :

```
C:\Program Files (x86)\RomstationRebase\config\architectures\
```

Ce dossier contient :

| Fichier | Rôle |
|---|---|
| `index.json` | Déclare toutes les architectures disponibles |
| `retroarch.json` | Correspondances systèmes → dossiers pour RetroArch / Lakka / ArkOS |
| `emulationstation.json` | Correspondances pour EmulationStation / Batocera |
| `anbernic-stock.json` | Correspondances pour le firmware Anbernic original |

---

## Déclarer une nouvelle architecture — index.json

Le fichier `index.json` liste toutes les architectures disponibles dans le menu déroulant de la fenêtre **Rebase vers…**.

Chaque entrée contient les champs suivants :

| Champ | Description |
|---|---|
| `id` | Identifiant unique de l'architecture (sans espaces) |
| `label` | Texte affiché dans la liste déroulante |
| `description` | Description courte de l'architecture |
| `folderTreeMapping` | Nom du fichier JSON contenant les correspondances systèmes → dossiers |
| `generateM3UByDefault` | Si `true`, l'option M3U est activée par défaut pour cette architecture |
| `isDefault` | Si `true`, cette architecture est sélectionnée par défaut au premier lancement. Un seul élément peut avoir cette valeur à `true`. |

**Exemple :**

```json
{
  "architectures": [
    {
      "id": "mon-setup",
      "label": "Mon setup personnel",
      "description": "Arborescence personnalisée pour ma carte SD",
      "folderTreeMapping": "mon-setup.json",
      "generateM3UByDefault": false,
      "isDefault": false
    }
  ]
}
```

---

## Définir les correspondances — fichier de mappage

Créer un fichier JSON (par exemple `mon-setup.json`) dans le même dossier, et y définir la correspondance entre chaque système RomStation et le dossier cible souhaité.

**Structure :**

```json
{
  "folderTreeMappings": [
    { "romStationSystem": "Playstation",     "targetFolder": "psx"  },
    { "romStationSystem": "Super Nintendo",  "targetFolder": "snes" },
    { "romStationSystem": "GameBoy Advance", "targetFolder": "gba"  }
  ]
}
```

| Champ | Description |
|---|---|
| `romStationSystem` | Nom exact du système tel qu'il apparaît dans RomStation |
| `targetFolder` | Nom du dossier à créer dans la destination |

> Les systèmes non déclarés dans le fichier de mappage seront ignorés lors du rebase.

---

## Référence — noms des systèmes RomStation

Les valeurs exactes à utiliser dans `romStationSystem` :

| Système RomStation | Exemples de dossiers cibles |
|---|---|
| `Playstation` | `psx`, `PS`, `ps1` |
| `Playstation 2` | `ps2` |
| `Playstation 3` | `ps3` |
| `PSP` | `psp`, `PSP` |
| `Nintendo DS` | `nds`, `NDS` |
| `Nintendo 3DS` | `3ds` |
| `Nintendo 64` | `n64`, `N64` |
| `GameBoy` | `gb`, `GB` |
| `GameBoy Color` | `gbc`, `GBC` |
| `GameBoy Advance` | `gba`, `GBA` |
| `GameCube` | `gc` |
| `Wii` | `wii` |
| `Wii U` | `wiiu` |
| `NES` | `nes`, `FC` |
| `Super Nintendo` | `snes`, `SFC` |
| `Megadrive` | `megadrive`, `MD`, `genesis` |
| `Mega-CD` | `segacd` |
| `Saturn` | `saturn` |
| `32X` | `sega32x` |
| `Game Gear` | `gamegear`, `GG` |
| `Master System` | `mastersystem`, `SMS` |
| `Neo-Geo` | `neogeo`, `NEOGEO` |
| `Arcade` | `arcade`, `MAME` |
| `Dreamcast` | `dreamcast`, `DC` |
| `PC Engine` | `pcengine` |
| `PC Engine CD` | `pcenginecd` |
| `Nintendo Switch` | `switch` |
| `DOS` | `dos` |
| `Naomi` | `naomi` |
| `Atomiswave` | `atomiswave` |
| `Model 2` | `model2` |
| `Model 3` | `model3` |
