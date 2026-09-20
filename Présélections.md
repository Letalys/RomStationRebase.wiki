**Français · [English](Presets)**

# Présélections

Une **présélection** est un fichier `.rsrgp` (*RomStation Rebase Game Preset*) qui retient :

- les jeux cochés
- tous les paramètres de la [fenêtre de rebase](Le-rebase)
- les règles modifiées jeu par jeu : Romset, M3U, Extraction, Conversion

---

## La zone Présélection

<div align="center">
  <img alt="Zone Présélection" src="images/01c-zone-preselection.png" />
</div>

- **Ouvrir…** (Ctrl+O) : coche les jeux du fichier et retient ses paramètres pour le prochain **Rebase vers…**. Aucune fenêtre ne s'ouvre
- **Enregistrer** (Ctrl+S) : enregistre dans le fichier chargé. Sans fichier chargé, demande un nom
- Flèche à droite d'**Enregistrer** : **Enregistrer sous…** (Ctrl+Maj+S)
- **Fermer** : ferme la présélection et décoche ses jeux

Le nom de la présélection apparaît dans la barre de titre, suivi d'un point tant que des modifications restent à enregistrer. RSRebase propose d'enregistrer avant de quitter, d'ouvrir une autre présélection ou de la fermer.

---

## Dans la fenêtre de rebase

**Enregistrer cette configuration**, à côté de **Démarrer**, enregistre les jeux et les paramètres de la fenêtre. La flèche donne **Enregistrer sous…**.

Les paramètres d'une présélection chargée ne remplacent pas les derniers paramètres utilisés sans présélection.

---

## Ouvrir une présélection d'un double-clic

L'association des fichiers `.rsrgp` se fait depuis RSRebase, que l'application vienne de l'installeur MSI ou du ZIP. Au premier enregistrement d'une présélection, RSRebase propose de la créer :

<div align="center">
  <img alt="Proposition d'association des fichiers .rsrgp" src="images/12-association.png" />
</div>

La question n'est posée qu'une fois. Dans **Paramètres**, section **Présélections**, le bouton **Associer les fichiers .rsrgp à RomStation Rebase** fait la même chose.

- Aucun droit administrateur. RSRebase se lance normalement, pas « en tant qu'administrateur »
- L'association vaut pour le compte Windows courant
- Avec plusieurs copies de RSRebase, les fichiers s'ouvrent avec la copie associée en dernier
- Un double-clic sur un fichier `.rsrgp` lance RSRebase et ouvre la présélection. Pendant un rebase, elle s'ouvre quand la fenêtre de rebase est refermée
- **Retirer l'association des fichiers .rsrgp**, dans les Paramètres, défait ce lien. À faire avant de désinstaller RSRebase ou de supprimer le dossier de la version ZIP : la désinstallation ne retire pas l'association
- En cas d'échec, le message porte le code [RSR-6006](Codes-erreur)

---

## Quand la bibliothèque a changé

À l'ouverture, RSRebase annonce les écarts avec la bibliothèque dans un seul dialogue, **avant de rien modifier** :

<div align="center">
  <img alt="Écarts dans la présélection" src="images/10-preselection-ecarts.png" />
</div>

- **IGNORÉS** : jeux absents de la bibliothèque. Ils seront retirés de la présélection au prochain enregistrement
- **RETROUVÉS** : jeux reconnus par leur titre et leur système, leur identifiant ayant changé
- **REMPLACÉE** : l'architecture de la présélection n'existe plus, l'architecture par défaut prend sa place
- **À VÉRIFIER** : dossier de destination introuvable, ou fichier créé par une version plus récente de RSRebase

**Continuer** ouvre la présélection, **Annuler l'ouverture** ne change rien.

---

## Le fichier

Un `.rsrgp` est un fichier texte au format JSON, que l'on peut copier, renommer ou partager. Sur une autre machine, les jeux sont retrouvés par leur identifiant RomStation, puis par leur titre et leur système.
