**Français · [English](The-rebase)**

# Le rebase

Le rebase copie les jeux cochés vers la destination, en suivant l'architecture cible choisie. **Rebase vers…**, dans la fenêtre principale, ouvre la fenêtre ci-dessous.

<div align="center">
  <img alt="Fenêtre de rebase" src="images/02-rebase.png" />
</div>

À l'ouverture, RSRebase analyse les fichiers des jeux cochés (taille, contenu des archives). Le tableau du bas se remplit : il annonce ce qui sera écrit pour chaque jeu, avant toute copie.

---

## Destination et architecture

**Destination** : la carte SD, la clé USB ou le dossier qui recevra les jeux. **Parcourir…** ouvre le sélecteur de dossier.

**Architecture cible préconfigurée** : la cible à servir, par exemple *ArkOS / dArkOS* pour une console Anbernic sous ArkOS. L'architecture fixe le nom des dossiers et les règles de chaque système. Voir [Architectures cibles](Architectures-cibles).

---

## Fichiers

| Paramètre | Rôle |
|---|---|
| **Archives** | *Extraire selon l'architecture (recommandé)* : seuls les systèmes dont l'émulateur ne lit pas les archives sont extraits. *Ne jamais extraire* : tout est copié tel quel. *Tout extraire (sauf romsets)* : toutes les archives sont extraites, sauf les romsets arcade |
| **Fichiers extraits** | *Automatique* : un fichier extrait seul prend le nom du jeu, plusieurs fichiers vont dans un dossier au nom du jeu. *Un dossier par jeu* : toujours un dossier |
| **Convertir avec les outils externes** | Active les conversions de la colonne Conversion. Voir [Outils externes](Outils-externes) |

Les liens **Gérer les architectures…** et **Gérer les outils externes…** ouvrent les deux fenêtres correspondantes.

---

## Métadonnées

| Paramètre | Rôle |
|---|---|
| **Copier les jaquettes** | Copie la jaquette de chaque jeu dans le dossier prévu par l'architecture, redimensionnée si la cible l'impose |
| **Générer…** | Écrit le fichier de métadonnées de la cible. Le libellé porte son nom : `gamelist.xml`, `miyoogamelist.xml`… Titre, description, année, développeur, éditeur, genres, joueurs |
| **Sauvegarder le fichier existant** | Garde une copie datée du fichier existant avant de le compléter, par exemple `gamelist.xml.20260920` |
| **Langue des métadonnées** | Français ou anglais. Une description absente en français est prise en anglais |

Un fichier de métadonnées déjà présent est **fusionné** : les jeux déjà listés, les favoris, les compteurs de parties et les entrées d'un autre outil sont conservés.

---

## Copie

| Paramètre | Rôle |
|---|---|
| **Si le fichier existe** | *Ignorer* : le fichier déjà présent est laissé. *Écraser* : il est remplacé |
| **Copies concurrentes** | Nombre de jeux copiés en même temps. Sur une carte SD, 2 à 4 suffisent |
| **Tentatives** | Nombre de nouveaux essais après un échec |
| **Délai entre tentatives** | Attente, en secondes, entre deux essais |

---

## Le tableau des jeux

| Colonne | Contenu |
|---|---|
| **Titre**, **Système**, **Fichiers** | Le jeu, son système, le nombre de fichiers qu'il compte dans RomStation |
| **Romset** | L'archive est copiée sous son nom d'origine, sans extraction ni M3U. Nécessaire pour l'arcade : `mslug.zip` ne doit pas devenir `Metal Slug.zip` |
| **M3U** | Une playlist réunit les disques du jeu |
| **Extraction** | L'archive est extraite au lieu d'être copiée |
| **Conversion** | L'outil externe qui convertira le jeu, ou *Aucune* |
| **Sortie** | Ce qui sera écrit. Au survol : la liste des fichiers |
| **Statut** | Prêt, puis Copie en cours, Extraction en cours ou Conversion en cours, enfin Terminé, Ignoré ou Échoué |
| **Erreur** | Le motif d'un échec, ou un avertissement sur une jaquette, suivi de son [code d'erreur](Codes-erreur) |

La dernière colonne porte un bouton qui **retire le jeu** de ce rebase. Il est aussi décoché dans la bibliothèque.

<div align="center">
  <img alt="Choix de la conversion pour un jeu" src="images/02b-rebase-conversion.png" />
</div>

### Valeurs de la colonne Sortie

| Valeur | Signification |
|---|---|
| Copie | Le fichier est copié sous le nom du jeu |
| Romset (nom d'origine) | L'archive garde son nom |
| Extraction | L'archive est extraite |
| 2 disques + M3U | Les disques sont numérotés et réunis dans une playlist |
| 2 versions | Plusieurs versions du même jeu (PAL, NTSC, révision), nommées d'après leur libellé RomStation, sans playlist |
| Dossier du jeu | Jeu DOS ou Windows : tout son dossier est copié |
| Converti en .chd | Le jeu passe par un outil externe |
| Sans correspondance | L'architecture n'a pas de dossier pour ce système : le jeu sera ignoré |

### Régler un jeu à part

Romset, M3U, Extraction et Conversion sont pré-remplis par l'architecture, et se modifient ligne par ligne pour le rebase en cours. L'architecture n'est pas modifiée.

Un interrupteur montre ce qui arrivera **à ce jeu**. Quand une règle ne le concerne pas, elle est éteinte et grisée, et son infobulle dit pourquoi :

- M3U d'un jeu à un seul disque
- Extraction d'un romset, ou quand le mode **Archives** choisi s'applique à tous les jeux
- Extraction allumée et verrouillée quand une conversion s'en charge
- Conversion sans outil capable de lire le contenu du jeu

---

## Pendant le rebase

**Démarrer** lance la copie. La barre du haut donne l'avancement global, le débit et le temps restant. **Pause** suspend les copies entre deux fichiers, **Annuler** arrête tout et supprime le fichier en cours d'écriture.

RSRebase vérifie avant de commencer que la destination existe, qu'elle a assez de place, et signale les systèmes sans correspondance.

**Afficher le journal** ouvre le [journal du rebase](Journal-du-rebase), qui se suit en direct.

---

## À la fin

<div align="center">
  <img alt="Rebase terminé" src="images/08-rebase-termine.png" />
</div>

<div align="center">
  <img alt="Message de fin" src="images/07-rebase-termine-dialogue.png" />
</div>

Un message résume le résultat : jeux réussis, échoués, ignorés, et nombre de dossiers dont les métadonnées ont été écrites. Le tableau garde le statut de chaque jeu. **Ouvrir le dossier** affiche la destination dans l'Explorateur.

---

## Ce que l'on trouve sur la carte

Résultat du rebase ci-dessus, avec l'architecture *ArkOS / dArkOS*, jaquettes et métadonnées activées :

```
gba\
    Advance Wars.zip
    Castlevania- Aria of Sorrow.zip
    gamelist.xml
    images\
        Advance Wars-image.png
        Castlevania- Aria of Sorrow-image.png
n64\
    Super Mario 64.zip
    gamelist.xml
    images\
        Super Mario 64-image.png
psx\
    Alundra.m3u
    gamelist.xml
    .Alundra\
        Alundra.cue
        Alundra.bin
    images\
        Alundra-image.png
snes\
    EarthBound.zip
    Mega Man X.zip
    Secret of Mana.zip
    gamelist.xml
    images\
        EarthBound-image.png
        Mega Man X-image.png
        Secret of Mana-image.png
```

Un jeu à plusieurs disques suit le même principe, avec un M3U qui liste ses disques :

```
psx\
    Chrono Cross.m3u
    .Chrono Cross\
        Chrono Cross (Disc 1).cue
        Chrono Cross (Disc 1).bin
        Chrono Cross (Disc 2).cue
        Chrono Cross (Disc 2).bin
```

- Une cartouche reste dans son zip, que l'émulateur lit
- Un jeu Playstation est extrait. Avec l'option **Dossier masqué** de l'architecture, ses fichiers vont dans un dossier au nom précédé d'un point, et le M3U à la racine est la seule entrée que liste EmulationStation
- Les noms internes d'une archive à plusieurs fichiers sont conservés : un `.cue` désigne son `.bin` par son nom
- Un caractère interdit dans un nom de fichier Windows est remplacé : `Castlevania: Aria of Sorrow` devient `Castlevania- Aria of Sorrow`
- RSRebase ne supprime jamais rien sur la destination
