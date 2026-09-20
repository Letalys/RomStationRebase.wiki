**Français · [English](Rebase-log)**

# Journal du rebase

Chaque rebase écrit un journal détaillé dans :

```
%LOCALAPPDATA%\RomStationRebase\logs\RSR_aaaammjj_hhmmss.log
```

Le nom porte la date et l'heure du démarrage. Les trente journaux les plus récents sont conservés.

---

## La fenêtre du journal

<div align="center">
  <img alt="Journal du rebase" src="images/09-journal.png" />
</div>

**Afficher le journal**, en bas de la fenêtre de rebase, ouvre le journal du rebase en cours, ou le plus récent. La fenêtre est indépendante : elle reste utilisable pendant que le rebase tourne, se place où l'on veut, et reste ouverte après la fermeture de la fenêtre de rebase.

| Élément | Rôle |
|---|---|
| **Filtrer** | N'affiche que les lignes dont le message contient le texte saisi : un titre de jeu, un nom de fichier |
| **Avertissements et erreurs uniquement** | Masque les lignes d'information |
| **Suivre** | Garde la dernière ligne à l'écran pendant que le journal s'écrit. Remonter à la molette coupe le suivi |
| **Ouvrir…** | Affiche un journal plus ancien |
| **Ouvrir le dossier** | Montre le fichier dans l'Explorateur |

Les avertissements ont un fond jaune, les erreurs un fond rouge. La ligne sélectionnée s'affiche en entier sous la liste. Les lignes sélectionnées se copient avec Ctrl+C.

<div align="center">
  <img alt="Journal filtré sur un jeu" src="images/09b-journal-filtre.png" />
</div>

---

## Ce que contient le journal

**Configuration.** La version de RSRebase, l'emplacement de RomStation, la présélection chargée, la destination, l'architecture, tous les paramètres de la fenêtre de rebase, et l'exécutable de chaque outil externe.

**Plan.** Pour chaque jeu : son dossier cible, puis chaque fichier avec sa source complète, sa destination et sa taille, ses playlists M3U et sa jaquette.

**Exécution.** Chaque étape avec son heure :

- début et fin de chaque jeu, avec sa durée
- chaque fichier copié, extrait ou converti, avec sa durée
- les fichiers déjà présents, ignorés
- les fichiers CUE écrits ou corrigés, les M3U écrits, les jaquettes copiées
- les nouvelles tentatives, avec l'erreur qui les a causées
- pour une conversion : l'extraction dans le dossier de travail, la ligne de commande, ce que l'outil a écrit, l'avancement par quarts, la taille du fichier converti
- les fichiers de métadonnées écrits, et leur sauvegarde
- la pause, la reprise, l'annulation
- le bilan : jeux réussis, échoués, ignorés, durée, volume, débit moyen

En cas d'échec, le journal garde le message d'erreur complet du système, plus précis que celui de la colonne **Erreur** du tableau, avec le même [code d'erreur](Codes-erreur).

---

## Format du fichier

Un texte en UTF-8, une ligne par évènement, trois champs séparés par des tabulations :

```
2026-09-20 12:00:52.431	INFO	Alundra (Playstation) : début
2026-09-20 12:01:07.902	INFO	.Alundra/Alundra.cue : écrit en 15,4 s
2026-09-20 12:01:08.115	WARN	images/Alundra-image.png : jaquette non copiée. Accès refusé
```

Les niveaux sont `INFO`, `WARN` et `ERROR`. Le fichier s'ouvre dans n'importe quel éditeur de texte, et se suit aussi en direct dans un outil comme CMTrace. Les messages sont écrits dans la langue de l'interface.

---

## Signaler un problème

Pour une [issue](https://github.com/Letalys/RomStationRebase/issues) sur un rebase qui s'est mal passé, joindre le journal : il contient la configuration et l'erreur d'origine.

Si RSRebase rencontre une erreur inattendue et se ferme, le détail est écrit dans un fichier `RSR_crash_….txt` du même dossier `logs`.
