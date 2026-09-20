**Français · [English](Presets)**

# Présélections

Une **présélection** est un fichier `.rsrgp` (*RomStation Rebase Game Preset*) qui retient :

- les jeux cochés
- tous les paramètres de la fenêtre de rebase : destination, architecture, archives, jaquettes, métadonnées, conversions, doublons, copies concurrentes, tentatives
- les règles modifiées jeu par jeu : Romset, M3U, Extraction, Conversion

Elle sert à retrouver une configuration de travail sans tout recocher : « mes jeux pour l'Anbernic », « la carte des enfants », « sauvegarde complète sur le NAS ».

---

## La zone Présélection

<div align="center">
  <img alt="Zone Présélection" src="images/01c-zone-preselection.png" />
</div>

À droite du logo, la zone **Présélection** affiche le nom du fichier chargé, ou *Aucune chargée*, et réunit ses actions :

| Bouton | Effet |
|---|---|
| **Ouvrir…** (Ctrl+O) | Charge un fichier `.rsrgp` : ses jeux sont cochés, ses paramètres retenus pour le prochain **Rebase vers…** |
| **Enregistrer** (Ctrl+S) | Enregistre dans le fichier chargé. Sans fichier chargé, demande un nom |
| Flèche à droite d'**Enregistrer** | **Enregistrer sous…** (Ctrl+Maj+S) |
| **Fermer** | Ferme la présélection et décoche ses jeux |

Ouvrir une présélection n'ouvre aucune fenêtre : le résultat se voit dans la bibliothèque, et **Rebase vers…** reste à cliquer.

Le nom de la présélection apparaît dans la barre de titre, suivi d'un point tant que des modifications restent à enregistrer. RSRebase propose d'enregistrer avant de quitter, d'ouvrir une autre présélection ou de la fermer.

---

## Dans la fenêtre de rebase

**Enregistrer cette configuration**, à côté de **Démarrer**, enregistre les jeux et les paramètres tels qu'ils sont réglés dans la fenêtre. La flèche donne **Enregistrer sous…**.

Quand une présélection est chargée, un bandeau le rappelle sous la destination. Ses paramètres lui appartiennent : ils ne remplacent pas les derniers paramètres utilisés sans présélection.

---

## Ouvrir une présélection d'un double-clic

L'association des fichiers `.rsrgp` se fait depuis RSRebase, que l'application vienne de l'installeur MSI ou du ZIP. L'installeur ne la crée pas.

Au premier enregistrement d'une présélection, RSRebase propose de la créer :

<div align="center">
  <img alt="Proposition d'association des fichiers .rsrgp" src="images/12-association.png" />
</div>

La question n'est posée qu'une fois. Elle n'apparaît pas si une copie de RSRebase est déjà associée.

A tout moment, dans **Paramètres**, section **Présélections**, le bouton **Associer les fichiers .rsrgp à RomStation Rebase** fait la même chose.

| | |
|---|---|
| **Droits** | Aucun droit administrateur. RSRebase se lance normalement, pas « en tant qu'administrateur » |
| **Portée** | Le compte Windows courant. Sur un PC partagé, chaque compte crée la sienne |
| **Plusieurs copies de RSRebase** | Les fichiers s'ouvrent avec la copie associée en dernier. Les Paramètres indiquent laquelle |
| **Copie déplacée ou mise à jour** | Si l'exécutable associé n'existe plus, RSRebase corrige l'association à son démarrage |

Les fichiers `.rsrgp` prennent alors leur icône dans l'Explorateur, et un double-clic lance RSRebase et ouvre la présélection. Si RSRebase tourne déjà, c'est la fenêtre ouverte qui la charge. Un rebase en cours n'est jamais interrompu : la présélection s'ouvrira quand la fenêtre de rebase sera refermée.

**Retirer l'association des fichiers .rsrgp** défait ce lien. A faire avant de désinstaller RSRebase ou de supprimer le dossier de la version ZIP : la désinstallation ne retire pas l'association.

En cas d'échec, le message porte le code [RSR-6006](Codes-erreur).

---

## Quand la bibliothèque a changé

Les jeux d'une présélection sont identifiés par leur identifiant RomStation. À l'ouverture, RSRebase compare le fichier à la bibliothèque et annonce les écarts dans un seul dialogue, **avant de rien modifier** :

<div align="center">
  <img alt="Écarts dans la présélection" src="images/10-preselection-ecarts.png" />
</div>

| Mention | Signification |
|---|---|
| **IGNORÉS** | Jeux absents de la bibliothèque. Ils seront retirés de la présélection au prochain enregistrement |
| **RETROUVÉS** | Jeux reconnus par leur titre et leur système, leur identifiant ayant changé |
| **REMPLACÉE** | L'architecture de la présélection n'existe plus : l'architecture par défaut prend sa place |
| **À VÉRIFIER** | Dossier de destination introuvable (support débranché), ou fichier créé par une version plus récente de RSRebase |

**Continuer** ouvre la présélection, **Annuler l'ouverture** ne change rien.

---

## Le fichier

Un `.rsrgp` est un fichier texte au format JSON, que l'on peut copier, renommer ou partager. Les fichiers `.rsr` écrits par une version de développement s'ouvrent toujours, par **Ouvrir…**. Sur une autre machine, les jeux sont retrouvés par leur identifiant RomStation, puis par leur titre et leur système.
