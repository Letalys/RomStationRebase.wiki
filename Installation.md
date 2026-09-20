**Français · [English](Installing)**

# Installation

## Prérequis

- **Windows 10 ou 11**, 64 bits
- **[RomStation](https://www.romstation.fr) installé**, lancé au moins une fois, avec des jeux téléchargés
- Environ **350 Mo** d'espace disque. Le runtime .NET 10 est fourni : ni .NET ni Java à installer

Le détail, et ce qu'il faut selon l'usage (lecteur de carte, outils de conversion, Internet), est dans la page [Prérequis](Prérequis).

---

## Téléchargement

Les fichiers sont sur la page [Releases du dépôt GitHub](https://github.com/Letalys/RomStationRebase/releases/latest).

| Version | Fichier | Description |
|---|---|---|
| **Installeur** (recommandé) | `RomStation-Rebase_x.x.x.msi` | Installe RSRebase avec raccourci et désinstallateur |
| **Portable** | `RomStation-Rebase_x.x.x.zip` | À extraire où l'on veut, puis lancer `RomStationRebase.exe` |

Les deux versions embarquent le runtime .NET 10 : rien d'autre n'est à installer.

---

## Installation via MSI

1. Double-cliquer sur le fichier `.msi` téléchargé
2. Suivre les étapes de l'assistant d'installation
3. Laisser le chemin d'installation par défaut, ou choisir un autre dossier

> Windows peut afficher un avertissement SmartScreen au premier lancement du MSI. Cliquer sur **Informations complémentaires** puis **Exécuter quand même** pour poursuivre.

---

## Version portable (ZIP)

1. Extraire le contenu du `.zip` dans le dossier de son choix
2. Lancer `RomStationRebase.exe`

---

## Où RSRebase range ses données

Quelle que soit la version, les données de l'utilisateur sont dans :

```
%LOCALAPPDATA%\RomStationRebase\
```

| Élément | Contenu |
|---|---|
| `user-preferences.json` | Langue, thème, tailles des fenêtres, derniers paramètres de rebase |
| `app-state.json` | Emplacement de RomStation, dernière vérification des mises à jour |
| `database\` | Copie de la base de RomStation, refaite à chaque démarrage |
| `architectures\` | Les architectures cibles, celles par défaut comme les vôtres |
| `tools\` | Les outils externes et l'emplacement de leur exécutable |
| `logs\` | Les journaux de rebase |
| `work\` | Dossier de travail des conversions, vidé après usage |

Le bouton **Ouvrir le dossier de données de RSRebase** des Paramètres y mène. Désinstaller RSRebase ne supprime pas ce dossier.

---

## Premier lancement

<div align="center">
<img width="520" height="480" alt="Splash" src="https://github.com/user-attachments/assets/7860ae70-d79d-4f69-87a1-3b9abaf878c8" />
</div>

**RomStation installé par son programme d'installation** : RSRebase trouve son dossier dans le registre Windows. Aucune action n'est requise.

**RomStation en version portable (ZIP)** : une fenêtre demande d'indiquer le dossier de RomStation, celui qui contient `RomStation.cfg`. L'emplacement est mémorisé.

---

## Mises à jour de RSRebase

### Savoir qu'une version est sortie

RSRebase vérifie une fois par jour, après le chargement de la bibliothèque, si une version plus récente est publiée sur GitHub. Il ne télécharge et n'installe rien.

| Où | Ce qui s'affiche |
|---|---|
| **Barre de statut** de la fenêtre principale | **↑ Mise à jour disponible : 1.4.0**. Un clic ouvre la page de la version sur GitHub |
| **Pied de la fenêtre Paramètres** | La version installée, suivie de **La version 1.4.0 est disponible.** Un clic ouvre la même page |
| **Paramètres**, section **À propos** | Le bouton **Vérifier les mises à jour** lance la vérification tout de suite, et la date de la dernière vérification est rappelée |

<div align="center">
  <img alt="Paramètres : version et mises à jour dans le pied de la fenêtre" src="images/05-parametres.png" />
</div>

Sans connexion Internet, rien ne s'affiche au démarrage. Le bouton **Vérifier les mises à jour** répond alors « Impossible de vérifier les mises à jour ».

Toutes les versions sont sur la [page Releases](https://github.com/Letalys/RomStationRebase/releases), avec leurs notes de version.

### Installer la nouvelle version

Fermer RSRebase, puis :

| Version | Marche à suivre |
|---|---|
| **Installeur MSI** | Télécharger le nouveau `.msi` et l'exécuter. Il remplace l'ancienne version, sans désinstallation préalable |
| **ZIP portable** | Extraire le nouveau `.zip` et remplacer le contenu de l'ancien dossier. Si le dossier change d'emplacement et que les fichiers `.rsrgp` étaient associés, RSRebase corrige l'association à son démarrage |

Les données ne sont pas dans le dossier de l'application : préférences, architectures, outils externes et journaux restent en place dans `%LOCALAPPDATA%\RomStationRebase\`. Les présélections sont des fichiers à vous, là où vous les avez enregistrées.

### Après la mise à jour

- Une architecture ou un outil par défaut ajouté par la nouvelle version apparaît au premier lancement
- Vos architectures et vos outils ne sont jamais écrasés, même ceux par défaut que vous avez modifiés. Pour recevoir les corrections apportées aux architectures par défaut : **Restaurer les architectures par défaut**, dans l'[éditeur d'architectures](Architectures-cibles). Vos architectures personnalisées sont conservées

### En venant de la 1.2.0

- Les architectures cibles ne sont plus lues dans le dossier d'installation. Au premier lancement, RSRebase copie ses huit architectures par défaut dans `%LOCALAPPDATA%\RomStationRebase\architectures\`. Une architecture écrite à la main dans l'ancien dossier `config\architectures` est à recréer dans l'[éditeur d'architectures](Architectures-cibles)
- Les jeux à plusieurs fichiers, les romsets arcade et les jeux au même titre ne portent plus le même nom qu'avant. Sur une carte remplie par la 1.2.0, ils ne seront pas reconnus comme déjà présents et seront copiés de nouveau. Les jeux à fichier unique gardent leur nom

---

## En cas de problème au démarrage

Consulter la page [Dépannage](Dépannage).
