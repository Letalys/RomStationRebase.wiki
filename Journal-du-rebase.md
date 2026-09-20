**Français · [English](Rebase-log)**

# Journal du rebase

Chaque rebase écrit un journal dans :

```
%LOCALAPPDATA%\RomStationRebase\logs\RSR_aaaammjj_hhmmss.log
```

Le nom porte la date et l'heure du démarrage. Les trente journaux les plus récents sont conservés.

---

## La fenêtre du journal

<div align="center">
  <img alt="Journal du rebase" src="images/09-journal.png" />
</div>

**Afficher le journal**, en bas de la fenêtre de rebase, ouvre le journal du rebase en cours, ou le plus récent. La fenêtre reste utilisable pendant le rebase, et reste ouverte après la fermeture de la fenêtre de rebase.

- **Filtrer** : n'affiche que les lignes qui contiennent le texte saisi
- **Avertissements et erreurs uniquement** : masque les lignes d'information
- **Suivre** : garde la dernière ligne à l'écran. Remonter à la molette coupe le suivi
- **Ouvrir…** : affiche un journal plus ancien
- **Ouvrir le dossier** : montre le fichier dans l'Explorateur

La ligne sélectionnée s'affiche en entier sous la liste. Les lignes sélectionnées se copient avec Ctrl+C.

<div align="center">
  <img alt="Journal filtré sur un jeu" src="images/09b-journal-filtre.png" />
</div>

---

## Ce que contient le journal

- La configuration : version de RSRebase, destination, architecture, paramètres de la fenêtre de rebase, outils externes
- Le plan : chaque fichier avec sa source, sa destination et sa taille
- Chaque étape avec son heure : fichiers copiés, extraits, convertis ou ignorés, nouvelles tentatives, métadonnées, bilan
- Pour une conversion : la ligne de commande et ce que l'outil a écrit
- Pour un échec : le message d'erreur complet, avec le même [code d'erreur](Codes-erreur) que la colonne **Erreur** du tableau

---

## Format du fichier

Un texte en UTF-8, une ligne par évènement, trois champs séparés par des tabulations :

```
2026-09-20 12:00:52.431	INFO	Alundra (Playstation) : début
2026-09-20 12:01:07.902	INFO	.Alundra/Alundra.cue : écrit en 15,4 s
2026-09-20 12:01:08.115	WARN	images/Alundra-image.png : jaquette non copiée. Accès refusé [RSR-5002]
```

Les niveaux sont `INFO`, `WARN` et `ERROR`. Les messages sont écrits dans la langue de l'interface.

---

## Signaler un problème

Joindre le journal à une [issue](https://github.com/Letalys/RomStationRebase/issues/new/choose) sur un rebase qui s'est mal passé. Il contient des chemins de l'ordinateur : le relire avant de le joindre.

Si RSRebase se ferme sur une erreur inattendue, le détail est écrit dans un fichier `RSR_crash_….txt` du même dossier `logs`.
