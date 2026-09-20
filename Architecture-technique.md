**Français · [English](Technical-architecture)**

# Architecture technique

- **C# et WPF**, pattern MVVM
- **.NET 10**, application autonome : le runtime est fourni, rien n'est à installer
- **IKVM**, pont Java vers .NET, pour lire la base **Apache Derby** de RomStation
- La base de RomStation est toujours lue **sur une copie**, l'original n'est jamais ouvert
- Architectures cibles et outils externes décrits par des fichiers **JSON**, modifiables depuis l'application
- Projet de tests **xUnit**

Le code source est sur [GitHub](https://github.com/Letalys/RomStationRebase), sous licence MIT.
