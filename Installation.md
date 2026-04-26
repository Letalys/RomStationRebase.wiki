# Installation

## Prérequis

Avant d'installer RSRebase, deux conditions sont nécessaires :

- **Windows 10 ou supérieur**
- **[RomStation](https://www.romstation.fr) installé et configuré** — RSRebase ne peut pas fonctionner sans une installation RomStation existante sur la machine
- **RomStation doit avoir été lancé au moins une fois** afin que sa base de données soit initialisée

---

## Téléchargement

Les fichiers sont disponibles sur la page [Releases du dépôt GitHub](https://github.com/Letalys/RomStationRebase/releases/latest).

Deux versions sont proposées :

| Version | Fichier | Description |
|---|---|---|
| **Installeur** (recommandé) | `RomStation-Rebase_x.x.x.msi` | Installe RSRebase avec raccourci et désinstallateur |
| **Portable** | `RomStation-Rebase_x.x.x.zip` | Extraire où souhaité et lancer `RomStationRebase.exe` |

Les deux versions embarquent le runtime .NET 10 — aucune installation supplémentaire n'est requise.

---

## Installation via MSI

1. Double-cliquer sur le fichier `.msi` téléchargé
2. Suivre les étapes de l'assistant d'installation
3. Laisser le chemin d'installation par défaut, ou choisir un dossier personnalisé

> Windows peut afficher un avertissement SmartScreen lors du premier lancement du MSI. Cliquer sur **"Informations complémentaires"** puis **"Exécuter quand même"** pour poursuivre l'installation.

---

## Version portable (ZIP)

1. Extraire le contenu du `.zip` dans le dossier de son choix
2. Lancer `RomStationRebase.exe`

Aucune installation n'est nécessaire. Les préférences sont sauvegardées dans le dossier d'extraction.

---

## Premier lancement

<div align="center">
<img width="520" height="480" alt="Splash" src="https://github.com/user-attachments/assets/7860ae70-d79d-4f69-87a1-3b9abaf878c8" />
</div>

Le comportement au démarrage dépend de la version de RomStation utilisée :

**RomStation installé via Setup.exe**
RSRebase détecte automatiquement le dossier d'installation de RomStation via le registre Windows. Aucune action n'est requise.

**RomStation en version portable (ZIP)**
RSRebase ne peut pas détecter automatiquement l'emplacement. Une fenêtre de sélection s'ouvre pour indiquer manuellement le dossier d'installation de RomStation.

## En cas de problème au démarrage

Consulter la page [Dépannage](Depannage).
