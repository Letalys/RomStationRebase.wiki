**Français · [English](Requirements)**

# Prérequis

Ce qu'il faut avant d'installer RSRebase. En résumé : **Windows 10 ou 11 en 64 bits, RomStation installé et lancé au moins une fois, et des jeux téléchargés dedans**.

---

## Indispensable

| Besoin | Détail |
|---|---|
| **Windows 10 ou 11, 64 bits** | RSRebase est une application Windows. Il n'existe pas de version 32 bits, macOS ou Linux |
| **[RomStation](https://www.romstation.fr) installé** | Par son programme d'installation ou en ZIP portable. RSRebase lit la bibliothèque de cette installation, sur la même machine |
| **RomStation lancé au moins une fois** | Sa base de données est créée à son premier démarrage |
| **Des jeux téléchargés dans RomStation** | RSRebase copie les fichiers présents sur le disque : un jeu seulement listé dans RomStation n'a rien à copier |
| **Environ 350 Mo d'espace disque** | Pour l'application, qui embarque son runtime .NET 10 : rien d'autre n'est à installer, ni .NET ni Java |
| **Une destination accessible en écriture** | Carte SD, clé USB, disque ou dossier, avec la place des jeux choisis. Un jeu extrait prend plus de place que son archive : la fenêtre de rebase annonce la taille avant de commencer |

Aucun droit administrateur n'est nécessaire pour utiliser RSRebase. L'installeur MSI en demande pour écrire dans `Program Files` ; la version ZIP n'en demande jamais.

---

## Selon l'usage

| Besoin | Pour |
|---|---|
| **RomStation fermé** | La synchronisation de la base (**Sync RomStation DB**) : sa base n'accepte qu'une connexion à la fois |
| **Un lecteur de carte SD** | Remplir la carte d'une console portable. Une carte en exFAT ou FAT32 convient |
| **chdman, DolphinTool ou maxcso** | La [conversion par outil externe](Outils-externes), facultative. chdman et DolphinTool sont déjà dans les émulateurs MAME et Dolphin que RomStation installe |
| **De la place sur le disque local** | Les conversions : elles passent par un dossier de travail, à la taille du plus gros jeu converti, extrait |
| **Une connexion Internet** | La vérification des mises à jour, au démarrage, qui interroge GitHub. RSRebase fonctionne sans |

---

## Avant le premier lancement

1. Installer [RomStation](https://www.romstation.fr) s'il ne l'est pas, et le lancer une fois jusqu'à l'affichage de sa bibliothèque
2. Y télécharger au moins un jeu
3. Fermer RomStation, puis [installer RSRebase](Installation)

Si RSRebase ne trouve pas RomStation ou sa base de données au démarrage, la page [Dépannage](Dépannage) donne la marche à suivre. Ce que RSRebase ne fait pas (sauvegardes de jeu, BIOS…) est dans la page [Limites](Limites).
