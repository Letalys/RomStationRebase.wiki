**Français · [English](Troubleshooting)**

# Dépannage

Chaque message d'erreur de RSRebase se termine par un code, comme `[RSR-3004]`. La page [Codes d'erreur](Codes-erreur) les liste tous.

---

## Au démarrage

### RomStation n'est pas détecté (RSR-1001)

RomStation est en version portable (ZIP), ou a été désinstallé ou déplacé.

- Cliquer sur **Parcourir…** et sélectionner le dossier racine de RomStation, celui qui contient `RomStation.cfg`

### La base de données RomStation n'est pas initialisée (RSR-1002)

RomStation n'a jamais été lancé sur cette machine.

- Lancer RomStation une première fois, le laisser démarrer complètement, puis relancer RSRebase

### La base de données RomStation est verrouillée (RSR-1004)

RomStation, ou un outil de base de données comme DBeaver, est ouvert en même temps que RSRebase.

- Fermer RomStation et tout outil qui accède à sa base, puis relancer RSRebase

### Fichier de configuration corrompu (RSR-1005, RSR-1006)

- `app-state.json` : cliquer **Continuer**. Le fichier est recréé
- `user-preferences.json` : cliquer **Réinitialiser**. Langue, thème et derniers paramètres de rebase reviennent à leur valeur par défaut

### Aucune architecture cible définie (RSR-2005)

Toutes les architectures ont été supprimées.

- Ouvrir **Paramètres**, **Modifier les architectures préconfigurées…**, puis **Restaurer les architectures par défaut**

---

## Pendant un rebase

### Le dossier de destination est invalide ou introuvable (RSR-2002, RSR-2003, RSR-2010)

Le chemin saisi est incomplet ou relatif, ou le support n'est plus connecté.

- Vérifier que Windows voit le support, puis désigner de nouveau la destination avec **Parcourir…**

### Espace disque insuffisant (RSR-2007, RSR-2008, RSR-3004)

- Libérer de la place, réduire la sélection, ou choisir **Ne jamais extraire** si la cible lit les archives
- Message **Espace insuffisant dans le dossier de travail** : libérer de la place sur le disque local. Une conversion a besoin de la place du plus gros jeu, extrait, dans `%LOCALAPPDATA%\RomStationRebase\work`

### Certains jeux passent en statut « Échoué » (RSR-3xxx)

- Chercher le code de la colonne **Erreur** dans la page [Codes d'erreur](Codes-erreur). Le [journal du rebase](Journal-du-rebase) garde le message d'erreur complet
- « fichier source introuvable » (RSR-3001) sur plusieurs jeux : faire une **Sync RomStation DB**
- Erreur sur la destination : vérifier que le support est connecté, qu'il reste de la place et qu'il n'est pas protégé en écriture

### Des jeux sont marqués « Sans correspondance »

L'architecture choisie n'a pas de dossier pour leur système. Ces jeux sont ignorés.

- Ajouter le système dans l'[éditeur d'architectures](Architectures-cibles), avec son dossier cible

### La colonne Conversion ne propose que « Aucune »

- L'exécutable de l'outil n'est pas indiqué : ouvrir **Gérer les outils externes…**
- Aucun outil ne lit le contenu du jeu. C'est le cas d'un jeu Dreamcast livré en `.cdi`, voir [Limites](Limites)
- Le jeu est un romset ou un jeu en dossier

### Une conversion échoue (RSR-4xxx)

Le jeu est marqué **Échoué** et les autres jeux continuent. Le [journal du rebase](Journal-du-rebase) garde la ligne de commande et ce que l'outil a écrit. Causes courantes :

- Version de l'outil trop ancienne : le bouton **Tester** de la fenêtre des outils le signale
- Disque local plein
- Archive de RomStation incomplète

---

## Sur la console

### Les jeux copiés n'apparaissent pas

- Vérifier que la carte est celle que la console lit pour les jeux. Sous ArkOS et dArkOS avec deux cartes, les jeux sont sur la seconde
- Dans EmulationStation, menu **UI SETTINGS** : **START ON SYSTEM** et **HIDE SYSTEM VIEW** peuvent limiter l'affichage à un seul système
- Relancer EmulationStation ou redémarrer la console

### Un jeu apparaît plusieurs fois, ou comme un dossier à ouvrir

EmulationStation liste le M3U et chacun de ses disques, ou le dossier d'un jeu extrait.

- Activer **Dossier masqué pour les jeux à plusieurs fichiers** dans l'architecture, voir [Architectures cibles](Architectures-cibles)
- Sur la console, laisser désactivée l'option d'EmulationStation qui affiche les fichiers cachés
- Les jeux copiés avant ce changement restent à leur ancien emplacement

### Un jeu Playstation ou Dreamcast ne se lance pas

- Vérifier que le système est marqué **Extraction** dans l'architecture : un CUE et son BIN dans un zip ne se chargent pas
- Un jeu à plusieurs disques se lance par son fichier `.m3u`
- Changer de disque en jeu : ouvrir le menu de RetroArch, puis **Disc Control**. Sur une Anbernic RG353V sous dArkOS, le menu s'ouvre avec **Select + X**

### Mes sauvegardes de RomStation ne sont pas sur la console

RSRebase ne transfère ni les sauvegardes de jeu ni les états sauvegardés. Ils restent dans RomStation, voir [Limites](Limites).

### Un jeu d'arcade ne se lance pas

FBNeo et MAME refusent un romset renommé.

- Activer **Nom d'origine** pour l'arcade, la Neo-Geo, Naomi et Atomiswave dans l'architecture
- Vérifier que le BIOS attendu (`neogeo.zip` par exemple) est présent sur la console

---

## Lors d'une synchronisation

### La synchronisation échoue : base verrouillée (RSR-1009)

- Fermer RomStation et tout outil qui accède à sa base, puis relancer **Sync RomStation DB**

---

## Dans la fiche d'un jeu

### « Ouvrir le dossier » : dossier introuvable

Le jeu a été déplacé ou supprimé dans RomStation depuis la dernière synchronisation.

- Faire une **Sync RomStation DB**

---

## Après une mise à jour de RSRebase

### Une architecture par défaut a été corrigée, mais la mienne n'a pas changé

Une mise à jour n'écrase pas les architectures.

- Cliquer **Restaurer les architectures par défaut** dans l'éditeur d'architectures. Les architectures personnalisées ne sont pas touchées, les modifications faites sur une architecture par défaut sont perdues

---

## L'application se ferme sur une erreur (RSR-9001, RSR-9003)

Le détail de l'erreur est écrit dans un fichier `RSR_crash_….txt`, dans `%LOCALAPPDATA%\RomStationRebase\logs`. Le joindre à l'issue.

---

## Problème non répertorié

Ouvrir une issue sur le [dépôt GitHub](https://github.com/Letalys/RomStationRebase/issues/new/choose) avec le modèle **Signaler un problème**, en précisant :

- La version de RSRebase, visible dans **Paramètres**
- La version de RomStation
- Les étapes pour reproduire le problème
- Le message d'erreur affiché avec son code, et le journal du rebase s'il s'agit d'une copie
