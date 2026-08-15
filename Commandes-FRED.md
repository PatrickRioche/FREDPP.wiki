# Commandes FRED dans FREDPP

Cette page donne une vue d’ensemble pratique de l’état de FREDPP v0.0.18. La référence historique complète est décrite dans [[Reference-historique-FRED]].

> Les manuels historiques restent la source de vérité du comportement FRED. Une commande historique non encore implémentée ne doit pas être présentée comme disponible dans FREDPP.

## Édition et buffers

| Commande | Rôle | État v0.0.18 |
|---|---|---|
| `A` | Append : insertion après la ligne courante | Disponible |
| `B` | Sélection / création d’un buffer | Disponible, formes historiques à compléter |
| `C` | Change : remplacement de lignes | Disponible |
| `D` | Delete : suppression de lignes | Disponible |
| `I` | Insert : insertion avant la ligne courante | Disponible |
| `L` | Liste le contenu d’un fichier | Disponible pour un nom de fichier |
| `M` | Move : déplacement de lignes entre buffers | Disponible ; sémantique inter-buffer réalignée en v0.0.17 |
| `P` | Print : impression de lignes | Disponible |
| `Z` | Positionnement silencieux de `.` | Disponible |
| `*` | Alias historique de `1,$` | Disponible |

## Modèles, tests et édition globale

| Commande | Rôle | État v0.0.18 |
|---|---|---|
| `G` | Global : exécute une commande sur les lignes correspondant à un modèle | Disponible sur un sous-ensemble de commandes imbriquées |
| `S` | Substitution | Disponible |
| `T` | Test de conformité à un modèle | Disponible, compatibilité historique encore à compléter |

`G` prend en charge les commandes imbriquées documentées par le projet, notamment `P`, `D`, `Z` et `S`. Les suites historiques les plus générales restent un chantier évolutif.

## Informations et options

| Commande | Rôle | État v0.0.18 |
|---|---|---|
| `FB` | Informations sur les buffers | Disponible |
| `FO` | Options en service | Disponible |
| `O+I(` / `O-I(` | Forme parenthésée des noms de buffers/registres | Disponible |
| `O+M` / `O-M` | Trace des commandes exécutées | Disponible, `O-M` par défaut |

## Messages et commentaires

| Commande | Rôle | État v0.0.18 |
|---|---|---|
| `JM` | Message avec retour à la ligne | Disponible |
| `JP` | Message sans retour à la ligne | Disponible |
| `"` | Commentaire : ignore le reste de la ligne | Disponible |

Dans les procédures, FREDPP prend en charge les formes délimitées et, depuis v0.0.17, les **délimiteurs historiques arbitraires** pour `JM` et `JP`.

## Fichiers et sortie

| Commande | Rôle | État v0.0.18 |
|---|---|---|
| `R` | Lecture d’un fichier | Disponible sur le sous-ensemble moderne documenté |
| `W` | Écriture | Disponible |
| `WA` | Écriture forcée ASCII | Disponible |
| `WU` | Écriture UTF-8 sans BOM | **Extension FREDPP** |
| `WB` | Écriture BCD/GCOS historique | Reconnue mais non prise en charge |
| `Q` | Arrêt normal | Disponible |
| `QQ` | Arrêt immédiat | Disponible |

Voir [[Fichiers-et-encodages]].

## Système et capture de sortie

| Commande | Rôle | État v0.0.18 |
|---|---|---|
| `!` | Exécute une commande du système hôte | Disponible |
| `ZG(buffer)...` | Capture la production destinée à l’affichage dans un buffer | Disponible |

## Procédures, labels et registres

Depuis v0.0.17 :

- labels de procédure `@(label)` ;
- saut `J(label)` ;
- sauts conditionnels `J(label)T` et `J(label)F` ;
- premier sous-ensemble des registres numériques historiques `N` ;
- enchaînement de plusieurs commandes sur une même ligne.

Voir [[Procedures-FREDPP]] et [[Registres-et-flot]].

## Aide intégrée

```text
?             index FRED
?commande     aide d’une commande FRED
?:            index FREDPP
```

FREDPP n’embarque que la documentation française des commandes effectivement disponibles.
