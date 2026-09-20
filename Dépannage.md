**Français · [English](Troubleshooting)**

# Dépannage

Cette page recense les situations les plus courantes et leur solution. Chaque message d'erreur de RSRebase se termine par un code, comme `[RSR-3004]` : la page [Codes d'erreur](Codes-erreur) les liste tous.

Si le problème n'y figure pas, ouvrir une issue sur le [dépôt GitHub](https://github.com/Letalys/RomStationRebase/issues), en joignant le [journal du rebase](Journal-du-rebase).

---

## Au démarrage

### RomStation n'est pas détecté (RSR-1001)

**Message affiché :** *RomStation n'a pas été détecté sur cette machine. Si vous utilisez la version ZIP portable, indiquez manuellement le dossier où RomStation est installé.*

**Causes possibles :**
- RomStation est installé en version portable (ZIP) : le registre Windows ne contient pas son emplacement
- RomStation a été désinstallé ou déplacé depuis la dernière utilisation de RSRebase

**Solution :** cliquer sur **Parcourir…** et sélectionner le dossier racine de RomStation, celui qui contient `RomStation.cfg`. Le chemin est mémorisé.

---

### La base de données RomStation n'est pas initialisée (RSR-1002)

**Message affiché :** *La base de données RomStation n'est pas encore initialisée.*

**Cause :** RomStation n'a jamais été lancé sur cette machine. Sa base de données est créée à son premier démarrage.

**Solution :** lancer RomStation une première fois, le laisser démarrer complètement, puis relancer RSRebase.

---

### La base de données RomStation est verrouillée (RSR-1004)

**Message affiché :** *RomStation est actuellement ouvert. Il est conseillé de le fermer avant de continuer.*

**Cause :** RomStation est ouvert en même temps que RSRebase. Les deux ne peuvent pas accéder ensemble à la base.

**Solution :** fermer RomStation, puis relancer RSRebase. Il est aussi possible de continuer en acceptant l'avertissement.

---

### La base de données est verrouillée par un outil tiers

**Message affiché :** *La base est verrouillée par un autre processus. Fermez DBeaver ou tout outil accédant à la base et réessayez.*

**Solution :** fermer l'outil en question, puis relancer RSRebase.

---

### Fichier de configuration corrompu (RSR-1005, RSR-1006)

**Message affiché :** *app-state.json est corrompu. RSRebase doit le recréer…* ou *user-preferences.json est corrompu. Réinitialiser les préférences par défaut ?*

**Solution :**
- Pour `app-state.json` : cliquer **Continuer**. RSRebase recrée le fichier et retrouve RomStation
- Pour `user-preferences.json` : cliquer **Réinitialiser**. Langue, thème et derniers paramètres de rebase reviennent à leur valeur par défaut

---

### Aucune architecture cible définie (RSR-2005)

**Message affiché :** *Aucune architecture cible définie. Rebase indisponible.*

**Cause :** toutes les architectures ont été supprimées.

**Solution :** ouvrir **Paramètres**, **Modifier les architectures préconfigurées…**, puis **Restaurer les architectures par défaut**.

---

## Pendant un rebase

### Le dossier de destination est invalide ou introuvable (RSR-2002, RSR-2003, RSR-2010)

**Cause :** le chemin saisi est incomplet ou relatif, ou le support (clé USB, carte SD, disque externe) n'est plus connecté.

**Solution :** vérifier que Windows voit le support, puis utiliser **Parcourir…** pour désigner de nouveau la destination.

---

### Espace disque insuffisant (RSR-2007, RSR-2008, RSR-3004)

**Cause :** la destination n'a pas la place des jeux sélectionnés. La taille annoncée tient compte de l'extraction : un jeu extrait prend plus de place que son archive.

**Solution :** libérer de la place, réduire la sélection, ou choisir **Ne jamais extraire** si la cible lit les archives.

Le message **Espace insuffisant dans le dossier de travail** concerne le disque local : une conversion a besoin de la place du plus gros jeu, extrait, dans `%LOCALAPPDATA%\RomStationRebase\work`.

---

### Certains jeux passent en statut « Échoué » (RSR-3xxx)

- Consulter la colonne **Erreur** du tableau : le code en fin de message renvoie à la page [Codes d'erreur](Codes-erreur). Le [journal du rebase](Journal-du-rebase) garde le message d'erreur complet
- Si plusieurs jeux sont touchés avec « fichier source introuvable » (RSR-3001) : faire une **Sync RomStation DB**, la bibliothèque a changé depuis le démarrage
- Si l'erreur vient de la destination : vérifier que le support est connecté, qu'il reste de la place et qu'il n'est pas protégé en écriture

---

### Des jeux sont marqués « Sans correspondance »

**Cause :** l'architecture choisie n'a pas de dossier pour leur système. Ces jeux sont ignorés.

**Solution :** ajouter le système dans l'[éditeur d'architectures](Architectures-cibles), avec son dossier cible.

---

### La colonne Conversion ne propose que « Aucune »

**Causes possibles :**
- L'exécutable de l'outil n'est pas indiqué : ouvrir **Gérer les outils externes…**
- Aucun outil ne lit le contenu du jeu. C'est le cas d'un jeu Dreamcast livré en `.cdi`, que chdman ne convertit pas : il est copié tel quel, et l'émulateur le lit
- Le jeu est un romset ou un jeu en dossier

---

### Une conversion échoue (RSR-4xxx)

Le journal garde la ligne de commande et ce que l'outil a écrit. Causes courantes :

- Version de l'outil trop ancienne : le bouton **Tester** de la fenêtre des outils le signale
- Disque local plein
- Archive de RomStation incomplète

Le jeu est marqué **Échoué**, rien n'est écrit sur la destination pour lui, et les autres jeux continuent.

---

## Sur la console

### Les jeux copiés n'apparaissent pas

- Vérifier que la carte est bien celle que la console lit pour les jeux. Sous ArkOS et dArkOS avec deux cartes, les jeux sont sur la seconde
- Dans EmulationStation, menu **UI SETTINGS** : **START ON SYSTEM** et **HIDE SYSTEM VIEW** peuvent limiter l'affichage à un seul système
- Relancer EmulationStation ou redémarrer la console pour qu'il relise les dossiers

---

### Un jeu apparaît plusieurs fois, ou comme un dossier à ouvrir

**Cause :** EmulationStation liste le M3U et chacun de ses disques, ou le dossier d'un jeu extrait.

**Solution :** activer **Dossier masqué pour les jeux à plusieurs fichiers** dans l'architecture, voir [Architectures cibles](Architectures-cibles). Sur la console, l'option d'EmulationStation qui affiche les fichiers cachés doit rester désactivée. Les jeux copiés avant ce changement restent à leur ancien emplacement : RSRebase ne supprime rien.

---

### Un jeu Playstation ou Dreamcast ne se lance pas

- Vérifier que le système est marqué **Extraction** dans l'architecture : un CUE et son BIN dans un zip ne se chargent pas
- Un jeu à plusieurs disques se lance par son fichier `.m3u`
- Changer de disque en jeu : ouvrir le menu de RetroArch, puis **Disc Control**. Sur une Anbernic RG353V sous dArkOS, le menu s'ouvre avec **Select + X**

---

### Mes sauvegardes de RomStation ne sont pas sur la console

C'est normal : RSRebase ne transfère ni les sauvegardes de jeu ni les états sauvegardés. Ils restent dans RomStation. Le détail est dans la page [Limites](Limites).

---

### Un jeu d'arcade ne se lance pas

**Cause probable :** le système n'est pas marqué **Nom d'origine**. FBNeo et MAME refusent un romset renommé.

**Solution :** activer **Nom d'origine** pour l'arcade, la Neo-Geo, Naomi et Atomiswave dans l'architecture. Vérifier aussi que le BIOS attendu (`neogeo.zip` par exemple) est présent sur la console.

---

## Lors d'une synchronisation

### La synchronisation échoue : base verrouillée (RSR-1009)

**Solution :** fermer RomStation et tout outil qui accède à sa base, puis relancer **Sync RomStation DB**.

---

## Dans la fiche d'un jeu

### « Ouvrir le dossier » : dossier introuvable

**Cause :** le jeu a été déplacé ou supprimé dans RomStation depuis la dernière synchronisation.

**Solution :** faire une **Sync RomStation DB**.

---

## Après une mise à jour de RSRebase

### Une architecture par défaut a été corrigée, mais la mienne n'a pas changé

Les architectures vivent dans le dossier de données de l'utilisateur, et une mise à jour ne les écrase pas. **Restaurer les architectures par défaut**, dans l'éditeur d'architectures, reprend les versions de la nouvelle release. Les architectures personnalisées ne sont pas touchées, les modifications faites sur une architecture par défaut sont perdues.

---

## L'application se ferme sur une erreur (RSR-9001, RSR-9003)

Le détail de l'erreur est écrit dans un fichier `RSR_crash_….txt`, dans `%LOCALAPPDATA%\RomStationRebase\logs`. Le joindre à l'issue.

---

## Problème non répertorié

Ouvrir une issue sur le [dépôt GitHub](https://github.com/Letalys/RomStationRebase/issues) en précisant :
- La version de RSRebase, visible dans **Paramètres**, section **À propos**
- La version de RomStation
- Les étapes pour reproduire le problème
- Le message d'erreur affiché avec son code, et le journal du rebase s'il s'agit d'une copie

Le modèle **Signaler un problème**, proposé à l'ouverture d'une issue, demande ces informations une à une.
