# Développement et tests

FREDPP est un projet C++20 construit avec CMake et validé sur plusieurs plateformes.

## Prérequis

- CMake **3.24+** ;
- compilateur **C++20** ;
- MSVC sous Windows, GCC/Clang sous Linux ;
- runners natifs pour les builds macOS et ARM64 utilisés par les releases.

## Windows

```powershell
.\scripts\build.bat
.\scripts\test.bat
```

Reconstruction propre :

```powershell
.\scripts\rebuild.bat
```

## Linux

```bash
./scripts/rebuild.sh gcc
./scripts/rebuild.sh clang
```

## Tests

FREDPP utilise **CTest** et fait évoluer sa suite de tests avec chaque sprint.

La v0.0.17 a été préparée avec **49/49 tests réussis sous Windows** et des validations natives sur les architectures macOS de release. La v0.0.18 maintient la suite complète et ajoute des validations du pager d’aide en mode non interactif.

## Politique de release

Les releases sont construites à partir des tags Git et produisent les artefacts correspondant aux plateformes supportées.

La v0.0.18 fournit notamment :

- Windows x64 ;
- Debian/Linux amd64 ;
- Debian/Linux ARM64 ;
- macOS Intel x64 ;
- macOS Apple Silicon ARM64 ;
- extension VS Code ;
- `SHA256SUMS.txt`.

## Identité d’un binaire

Dans FREDPP :

```text
?version
```

permet d’obtenir :

- le numéro de version ;
- le commit Git utilisé lors de la configuration ;
- l’état propre ou modifié des sources.

## Documentation

La documentation historique française est conservée comme source. Le système d’aide embarquée sélectionne uniquement les pages relatives aux commandes disponibles.

## Règle de maintenance conseillée pour le Wiki

Lors d’une nouvelle release :

1. mettre à jour la mention de version de `Home.md`, `_Sidebar.md` et `_Footer.md` ;
2. vérifier `CHANGELOG.md` et la page de release ;
3. mettre à jour [[Commandes-FRED]] ;
4. ajouter les nouvelles capacités de procédures ou de fichiers dans leurs pages dédiées ;
5. ne déplacer une construction de « historique » à « disponible » qu’après validation par les tests et la documentation du dépôt.
