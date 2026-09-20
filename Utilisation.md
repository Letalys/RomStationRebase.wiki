**Français · [English](Usage)**

# Utilisation

## La bibliothèque

<div align="center">
  <img alt="Bibliothèque" src="images/01-bibliotheque.png" />
</div>

La fenêtre principale se compose de quatre zones :

- **En haut** : la zone **Présélection**, puis les boutons **Sync RomStation DB**, **Tout sélectionner**, **Tout désélectionner**, **Rebase vers…** et **Paramètres**
- **À gauche** : la liste des systèmes de la bibliothèque RomStation, avec le nombre de jeux de chacun
- **Au centre** : les jeux, en mosaïque de jaquettes ou en liste détaillée
- **À droite** : l'abécédaire, pour sauter à une lettre

<div align="center">
  <img alt="Bibliothèque en liste" src="images/01b-bibliotheque-liste.png" />
</div>

La barre de statut, en bas, rappelle le nombre de jeux sélectionnés et la date de la dernière synchronisation. Quand une nouvelle version existe, un lien **Mise à jour disponible** y apparaît : voir [Mises à jour de RSRebase](Installation#mises-à-jour-de-rsrebase).

---

## Synchroniser la bibliothèque

RSRebase travaille sur une copie de la base de données de RomStation, refaite à chaque démarrage. Le bouton **Sync RomStation DB** la refait sans relancer l'application, par exemple après avoir téléchargé des jeux dans RomStation.

> RomStation doit être fermé pendant la synchronisation : sa base n'accepte qu'une connexion à la fois. RSRebase le rappelle et demande confirmation.

---

## Parcourir et filtrer

**Par système** : cocher ou décocher un système dans la liste de gauche l'affiche ou le masque. **Afficher les consoles vides**, en haut de la liste, montre aussi les systèmes sans jeu.

**Par titre** : le champ **Rechercher un jeu…**.

**Par lettre** : l'abécédaire de droite.

**Tri** : le menu **Trier** classe par titre ou par système.

**Affichage** : les deux icônes en haut à droite basculent entre mosaïque et liste. En mosaïque, le menu **Taille** propose Normal et Grand.

**Problèmes uniquement** : ce bouton n'apparaît que si la bibliothèque contient des jeux sans jaquette ou dont le fichier manque. Il n'affiche qu'eux.

---

## Fiche d'un jeu

<div align="center">

<img width="822" height="694" alt="Gamedetails-view" src="https://github.com/user-attachments/assets/78d9b9ff-a590-4196-b85a-acfef64c7e48" />

</div>

La fiche s'ouvre par un **double-clic** sur un jeu, ou par l'**icône œil** qui apparaît au survol.

Elle montre la jaquette, le système, l'année, le développeur, l'éditeur, le nombre de joueurs, les genres, les langues et la description de RomStation. Deux boutons ouvrent la page du jeu sur le site RomStation et son dossier dans l'Explorateur.

---

## Sélectionner les jeux

Cocher la case d'un jeu l'ajoute au prochain rebase.

- **Tout cocher** et **Tout décocher**, en bas de la liste des systèmes, agissent sur les jeux affichés
- **Tout sélectionner** et **Tout désélectionner**, en haut, agissent sur toute la bibliothèque

**Masquer un système ne décoche pas ses jeux.** Les filtres changent l'affichage, pas la sélection. Pour que rien ne soit caché :

- Le badge **N jeux sélectionnés**, à côté de « Tous les jeux », compte tous les jeux cochés, y compris ceux que les filtres masquent. Sa croix vide toute la sélection
- Chaque système de la liste affiche son propre nombre de jeux cochés

Pour retrouver une sélection d'une fois sur l'autre, voir les [présélections](Présélections).

---

## Lancer un rebase

**Rebase vers…** ouvre la fenêtre de rebase avec les jeux cochés. La suite est décrite dans [Le rebase](Le-rebase).

---

## Paramètres

<div align="center">
  <img alt="Paramètres" src="images/05-parametres.png" />
</div>

| Section | Contenu |
|---|---|
| **Général** | Langue de l'interface : automatique, français ou anglais. Un changement de langue demande de redémarrer l'application |
| **Affichage** | Thème clair ou sombre, appliqué tout de suite |
| **Emplacements** | Ouvrir le dossier d'installation, le dossier de données de RSRebase, le dossier de RomStation |
| **Architectures cibles préconfigurées** | Ouvrir l'[éditeur d'architectures](Architectures-cibles) et la fenêtre des [outils externes](Outils-externes) |
| **Présélections** | Associer les fichiers `.rsrgp` à RSRebase, voir [Présélections](Présélections) |
| **À propos** | Dépôt GitHub, wiki, vérification des mises à jour. La version installée et l'état des mises à jour sont dans le pied de la fenêtre, toujours visible |
