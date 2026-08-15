# Installation

FREDPP v0.0.18 est distribué sous plusieurs formes afin de couvrir les principales plateformes de bureau et les systèmes ARM64.

## Paquets officiels

La release v0.0.18 publie des artefacts pour :

- **Windows x64** ;
- **Debian/Linux amd64** ;
- **Debian/Linux ARM64** ;
- **macOS Intel x64** ;
- **macOS Apple Silicon ARM64** ;
- **Visual Studio Code** via l’extension FREDPP ;
- un manifeste de **sommes SHA-256**.

Téléchargez toujours les binaires depuis les Releases officielles du dépôt.

## Windows

Le paquet portable Windows contient `fredpp.exe`.

> FREDPP n’est pas encore signé numériquement. Sous Windows 11, SmartScreen ou Smart App Control peut afficher un avertissement. Vérifiez que le fichier provient bien de la Release GitHub officielle avant toute autorisation.

Pour un build Debug depuis les sources :

```powershell
.\scripts\build.bat
.\scripts\test.bat
```

Pour reconstruire entièrement puis tester :

```powershell
.\scripts\rebuild.bat
```

## Linux / Debian

Build GCC :

```bash
./scripts/rebuild.sh gcc
```

Build Clang :

```bash
./scripts/rebuild.sh clang
```

Le projet fournit des paquets pour `amd64` et `arm64`.

## macOS

Depuis v0.0.17, les releases incluent des archives natives pour :

- Intel x64 ;
- Apple Silicon arm64.

Les exécutables macOS ne sont pas encore signés ni notarisés.

## Compilation depuis les sources

Prérequis principaux :

- **CMake 3.24 ou plus récent** ;
- un compilateur compatible **C++20** ;
- sous Windows, Visual Studio avec la charge de travail de développement C++ Desktop.

## Vérifier l’installation

Lancez FREDPP puis entrez :

```text
?version
```

La commande affiche la version du logiciel, le commit Git utilisé lors de la configuration et l’état des sources.

Voir aussi : [[Premiers-pas]] et [[Developpement-et-tests]].
