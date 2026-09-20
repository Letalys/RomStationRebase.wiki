**Français · [English](Usage)**

# Utilisation

## La bibliothèque

<div align="center">
  <img alt="Bibliothèque" src="images/01-bibliotheque.png" />
</div>

- **En haut** : la zone **Présélection**, puis les boutons **Sync RomStation DB**, **Tout sélectionner**, **Tout désélectionner**, **Rebase vers…** et **Paramètres**
- **À gauche** : les systèmes de la bibliothèque RomStation, avec le nombre de jeux de chacun
- **Au centre** : les jeux, en mosaïque de jaquettes ou en liste détaillée
- **À droite** : l'abécédaire, pour sauter à une lettre
- **En bas** : la barre de statut, avec le nombre de jeux sélectionnés, la date de la dernière synchronisation et le lien **Mise à jour disponible** quand une nouvelle version existe, voir [Mises à jour de RSRebase](Installation#mises-à-jour-de-rsrebase)

<div align="center">
  <img alt="Bibliothèque en liste" src="images/01b-bibliotheque-liste.png" />
</div>

---

## Synchroniser la bibliothèque

RSRebase travaille sur une copie de la base de données de RomStation, refaite à chaque démarrage. Le bouton **Sync RomStation DB** la refait sans relancer l'application, par exemple après avoir téléchargé des jeux dans RomStation.

> RomStation doit être fermé pendant la synchronisation.

---

## Parcourir et filtrer

- **Par système** : cocher ou décocher un système dans la liste de gauche. **Afficher les consoles vides** montre aussi les systèmes sans jeu
- **Par titre** : le champ **Rechercher un jeu…**
- **Par lettre** : l'abécédaire de droite
- **Tri** : le menu **Trier**, par titre ou par système
- **Affichage** : les deux icônes en haut à droite basculent entre mosaïque et liste. En mosaïque, le menu **Taille** propose Normal et Grand
- **Problèmes uniquement** : n'affiche que les jeux sans jaquette ou dont le fichier manque. Le bouton n'apparaît que si la bibliothèque en contient

---

## Fiche d'un jeu

<div align="center">

<img width="822" height="694" alt="Gamedetails-view" src="https://github.com/user-attachments/assets/78d9b9ff-a590-4196-b85a-acfef64c7e48" />

</div>

La fiche s'ouvre par un **double-clic** sur un jeu, ou par l'**icône œil** qui apparaît au survol. Deux boutons ouvrent la page du jeu sur le site RomStation et son dossier dans l'Explorateur.

---

## Sélectionner les jeux

Cocher la case d'un jeu l'ajoute au prochain rebase.

- **Tout cocher** et **Tout décocher**, en bas de la liste des systèmes, affichent ou masquent tous les systèmes. Ils ne changent pas la sélection des jeux
- **Tout sélectionner** et **Tout désélectionner**, en haut, agissent sur les jeux affichés

**Masquer un système ne décoche pas ses jeux.**

- Le badge **N jeux sélectionnés** compte tous les jeux cochés, y compris ceux que les filtres masquent. Sa croix vide toute la sélection
- Chaque système de la liste affiche son propre nombre de jeux cochés

Pour retrouver une sélection d'une fois sur l'autre, voir les [présélections](Présélections).

---

## Lancer un rebase

**Rebase vers…** ouvre la fenêtre de rebase avec les jeux cochés : voir [Le rebase](Le-rebase).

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
| **À propos** | Dépôt GitHub, wiki, vérification des mises à jour |
