# FAQ

## Quelle est la version actuelle documentée par ce Wiki ?

**v0.0.18**.

Dans FREDPP, utilisez :

```text
?version
```

pour connaître la version exacte de votre exécutable.

## `?` et `?:`, quelle différence ?

```text
?    langage et commandes FRED disponibles
?:   outils, informations et extensions propres à FREDPP
```

Depuis v0.0.18, cette séparation est volontaire.

## Pourquoi certaines commandes historiques apparaissent-elles dans le Wiki sans être utilisables ?

Parce que FREDPP reconstruit progressivement FRED. La page [[Reference-historique-FRED]] documente la cible historique, tandis que [[Commandes-FRED]] décrit l’état réellement disponible.

## Comment quitter sans perdre mon travail ?

```text
Q
```

refuse normalement de quitter si un buffer a été modifié.

```text
QQ
```

force l’arrêt immédiat.

## Comment afficher tous les buffers ?

```text
FB
```

L’ancienne commande FREDPP `:buffers` a été supprimée au profit de la commande FRED historique.

## Comment effacer l’écran ?

```text
:cls
```

Cette commande est propre à FREDPP.

## Comment écrire en UTF-8 ?

```text
WU
```

`WU` est une extension FREDPP qui écrit en UTF-8 sans BOM.

## `WB` fonctionne-t-il ?

La forme est reconnue pour conserver la signification historique, mais l’écriture BCD/GCOS n’est pas prise en charge.

## Puis-je lancer une procédure sans écrire `.fredpp` ?

Oui, depuis v0.0.16.

```text
fredpp ma_procedure
```

est recherché comme une procédure FREDPP selon les emplacements configurés par le projet.

## Où vont les arguments d’une procédure ?

Dans `B(0)`, un argument par ligne.

## Les labels et sauts conditionnels sont-ils disponibles ?

Oui depuis v0.0.17 :

```text
@(label)
J(label)
J(label)T
J(label)F
```

## Que se passe-t-il si une procédure rencontre une erreur ?

FREDPP conserve l’état utile et revient en mode interactif pour permettre le diagnostic, plutôt que de fermer immédiatement l’éditeur.

## Quelles plateformes sont distribuées ?

La release v0.0.18 prévoit Windows x64, Debian/Linux amd64, Debian/Linux ARM64, macOS Intel x64 et macOS Apple Silicon ARM64, ainsi que l’extension VS Code.
