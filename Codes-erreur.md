**Français · [English](Error-codes)**

# Codes d'erreur

Depuis la version 1.3.0, chaque message d'erreur de RSRebase se termine par un code entre crochets :

```
Espace disque insuffisant sur le support cible. [RSR-3004]
```

<div align="center">
  <img alt="Un message d'erreur et son code" src="images/11-code-erreur.png" />
</div>

Le code se retrouve dans la colonne **Erreur** de la fenêtre de rebase, dans les dialogues et dans le [journal du rebase](Journal-du-rebase). Un code garde le même sens d'une version à l'autre. Le citer dans une [issue](https://github.com/Letalys/RomStationRebase/issues/new/choose) suffit à situer le problème.

Le premier chiffre donne la famille :

| Famille | Domaine |
|---|---|
| **1xxx** | Démarrage, RomStation et sa base de données |
| **2xxx** | Contrôles faits avant de démarrer un rebase |
| **3xxx** | Copie et extraction d'un jeu |
| **4xxx** | Conversion par outil externe |
| **5xxx** | Métadonnées et jaquettes |
| **6xxx** | Présélections |
| **7xxx** | Architectures cibles et outils externes |
| **9xxx** | Erreurs inattendues |

---

## 1xxx : démarrage

| Code | Signification | Que faire |
|---|---|---|
| **RSR-1001** | RomStation n'a pas été trouvé sur la machine | Cliquer sur **Parcourir…** et désigner le dossier qui contient `RomStation.cfg` |
| **RSR-1002** | La base de données de RomStation n'est pas initialisée | Lancer RomStation une fois, le laisser démarrer, puis relancer RSRebase |
| **RSR-1003** | La base de données de RomStation est incomplète ou corrompue | Lancer RomStation pour vérifier qu'il fonctionne. S'il démarre normalement, relancer RSRebase |
| **RSR-1004** | La base est verrouillée par un autre programme | Fermer RomStation et tout outil qui lit sa base (DBeaver…), puis relancer |
| **RSR-1005** | `app-state.json` est illisible | Cliquer **Continuer** : RSRebase recrée le fichier |
| **RSR-1006** | `user-preferences.json` est illisible | Cliquer **Réinitialiser** : les préférences reviennent à leur valeur par défaut |
| **RSR-1007** | Le démarrage a échoué pour une autre raison | Relever le message affiché et ouvrir une issue |
| **RSR-1008** | La bibliothèque n'a pas pu être chargée | Fermer RomStation, relancer RSRebase. Si l'erreur revient, ouvrir une issue |
| **RSR-1009** | La synchronisation de la base a échoué | Fermer RomStation et tout outil qui lit sa base, puis relancer **Sync RomStation DB** |

## 2xxx : avant le rebase

| Code | Signification | Que faire |
|---|---|---|
| **RSR-2001** | Aucune destination n'est indiquée | Choisir un dossier avec **Parcourir…** |
| **RSR-2002** | Le chemin de destination n'est pas complet | Saisir un chemin absolu, par exemple `E:\` ou `D:\Roms` |
| **RSR-2003** | La lettre de lecteur n'existe pas | Brancher le support, ou choisir un autre lecteur |
| **RSR-2004** | Le dossier de destination n'a pas pu être créé | Vérifier les droits d'écriture et que le support n'est pas protégé |
| **RSR-2005** | Aucune architecture cible n'est sélectionnée | Choisir une architecture. S'il n'en reste aucune : **Restaurer les architectures par défaut** dans l'éditeur |
| **RSR-2006** | Aucun jeu n'est sélectionné | Cocher des jeux dans la bibliothèque |
| **RSR-2007** | La destination n'a pas assez de place | Libérer de la place, réduire la sélection, ou choisir **Ne jamais extraire** si la cible lit les archives |
| **RSR-2008** | Le dossier de travail des conversions n'a pas assez de place | Libérer de la place sur le disque local : une conversion a besoin de la taille du plus gros jeu, extrait |
| **RSR-2009** | Les métadonnées n'ont pas pu être lues dans la base | Faire une **Sync RomStation DB**, puis réessayer |
| **RSR-2010** | Le dossier de destination n'existe pas | Vérifier que le support est branché, ou recréer le dossier |

## 3xxx : copie et extraction

Ces codes apparaissent dans la colonne **Erreur**, jeu par jeu. Les autres jeux continuent.

| Code | Signification | Que faire |
|---|---|---|
| **RSR-3001** | Le fichier du jeu est introuvable dans RomStation | Faire une **Sync RomStation DB** : le jeu a été déplacé ou supprimé. Sinon, le retélécharger dans RomStation |
| **RSR-3002** | La destination n'est plus accessible | Vérifier que le support est toujours branché |
| **RSR-3003** | Accès refusé | Vérifier les droits d'écriture, le loquet de protection de la carte SD, et qu'un antivirus ne bloque pas l'écriture |
| **RSR-3004** | Disque plein | Libérer de la place sur la destination |
| **RSR-3005** | Archive invalide ou illisible | Le zip de RomStation est abîmé : retélécharger le jeu dans RomStation |
| **RSR-3006** | Archive refusée : une entrée pointe hors du dossier cible | L'archive n'est pas sûre, elle n'est pas extraite. Signaler le jeu dans une issue |
| **RSR-3007** | Copie interrompue par une erreur d'entrée-sortie | Support instable ou retiré. Vérifier la carte, réessayer avec moins de copies concurrentes |
| **RSR-3008** | Le lecteur de destination a disparu | Rebrancher le support |
| **RSR-3099** | Erreur de copie non répertoriée | Consulter le journal du rebase, qui garde le message complet, et ouvrir une issue |

## 4xxx : conversion

| Code | Signification | Que faire |
|---|---|---|
| **RSR-4001** | L'outil prévu pour ce jeu n'est pas disponible | Ouvrir **Gérer les outils externes…** et indiquer son exécutable |
| **RSR-4002** | L'exécutable de l'outil est introuvable à l'emplacement indiqué | Refaire **Parcourir…**. RomStation a peut-être mis à jour l'émulateur qui le contient |
| **RSR-4003** | L'outil n'a pas pu être lancé | Vérifier que le fichier est bien un programme Windows, et qu'un antivirus ne le bloque pas |
| **RSR-4004** | L'outil s'est terminé sur une erreur | Lire ce que l'outil a écrit, dans le journal du rebase. Causes courantes : archive incomplète, version trop ancienne |
| **RSR-4005** | L'outil s'est terminé sans produire de fichier | Même démarche que pour RSR-4004 |
| **RSR-4006** | L'outil ne répond plus : il a été arrêté | Réessayer. Si cela se reproduit sur le même jeu, le signaler |
| **RSR-4007** | Le fichier à convertir n'a pas été trouvé dans l'archive | L'archive de RomStation ne contient pas ce que RSRebase attendait. Signaler le jeu |
| **RSR-4008** | Version de l'outil trop ancienne | Mettre à jour MAME ou Dolphin, ou l'émulateur dans RomStation |
| **RSR-4009** | L'outil n'a pas répondu au bouton **Tester** | Vérifier que l'exécutable est le bon programme |

## 5xxx : métadonnées et jaquettes

| Code | Signification | Que faire |
|---|---|---|
| **RSR-5001** | Le fichier de métadonnées d'un système n'a pas pu être écrit | Vérifier que le fichier n'est pas ouvert ailleurs ni en lecture seule. Les jeux sont bien copiés |
| **RSR-5002** | Une jaquette n'a pas pu être copiée | Le jeu est bien copié. Vérifier la place et les droits, puis relancer le rebase : seule la jaquette sera écrite |

## 6xxx : présélections

| Code | Signification | Que faire |
|---|---|---|
| **RSR-6001** | Le fichier de présélection est illisible | Vérifier qu'il existe encore et que le support est branché |
| **RSR-6002** | Le fichier n'est pas un JSON valide | Il a été modifié à la main : corriger la syntaxe, ou repartir d'une présélection enregistrée par RSRebase |
| **RSR-6003** | Ce fichier n'est pas une présélection de RSRebase | Choisir un fichier `.rsrgp` |
| **RSR-6004** | Aucun jeu de la présélection n'existe dans la bibliothèque | La présélection vient d'une autre bibliothèque RomStation, ou ses jeux ont été supprimés |
| **RSR-6005** | La présélection n'a pas pu être enregistrée | Vérifier les droits d'écriture du dossier choisi |
| **RSR-6006** | L'association des fichiers `.rsrgp` n'a pas pu être créée ou retirée | Lancer RSRebase normalement, pas en tant qu'administrateur, et vérifier qu'un outil de sécurité ne bloque pas l'écriture au registre du compte |

## 7xxx : architectures et outils

| Code | Signification | Que faire |
|---|---|---|
| **RSR-7001** | La liste des architectures n'a pas pu être lue | `architectures\index.json` est abîmé : **Restaurer les architectures par défaut** |
| **RSR-7002** | La table des systèmes d'une architecture n'a pas pu être lue | Le fichier de cette architecture est abîmé : le corriger, ou supprimer l'architecture et la recréer |
| **RSR-7003** | Une architecture n'a pas pu être enregistrée | Vérifier les droits d'écriture du dossier de données de RSRebase |
| **RSR-7004** | Un outil externe n'a pas pu être enregistré | Même démarche que pour RSR-7003 |

## 9xxx : erreurs inattendues

| Code | Signification | Que faire |
|---|---|---|
| **RSR-9001** | Erreur inattendue dans l'interface | L'application se ferme. Le détail est dans un fichier `RSR_crash_….txt` du dossier `logs` : le joindre à une issue |
| **RSR-9002** | Erreur inattendue dans une tâche de fond | Relever le message et ouvrir une issue |
| **RSR-9003** | Erreur fatale | Même démarche que pour RSR-9001 |

---

## Signaler une erreur

Ouvrir une [issue](https://github.com/Letalys/RomStationRebase/issues/new/choose) avec le modèle **Signaler un problème**, en indiquant le code et en joignant le journal du rebase (`%LOCALAPPDATA%\RomStationRebase\logs`).
